# Behaviors (advices)

A behavior is the middleware that the framework runs around the code its matching rule selects. In the API it is
called an *advice*, and this reference uses the API names, which are what you type and what error messages show:
behavior class = aspect, behavior = advice, matching rule = pointcut, call context = joinpoint, applying behaviors =
weaving, class extension = introduction (see [Terms in the API](../README.md#terms-in-the-api)).

An advice is a public method of an aspect class with one of the advice attributes from `Go\Lang\Attribute`.
It receives the joinpoint, which gives access to the intercepted call. A method carries at most one advice attribute.

## Advice types

| Attribute          | Runs |
|--------------------|------|
| `#[Before]`        | Before the joinpoint. It can change the arguments with `setArguments()`. |
| `#[After]`         | After the joinpoint, also when it throws (like `finally`). |
| `#[AfterThrowing]` | When the joinpoint throws. It receives the exception as the second argument; the exception is rethrown afterwards. |
| `#[Around]`        | Instead of the joinpoint. It decides whether to call `proceed()`, and its return value becomes the result. |

```php
use Go\Aop\Aspect;
use Go\Aop\Intercept\MethodInvocation;
use Go\Lang\Attribute\AfterThrowing;
use Go\Lang\Attribute\Around;
use Psr\Log\LoggerInterface;

class ServiceAspect implements Aspect
{
    public function __construct(private readonly LoggerInterface $logger) {}

    #[Around('execution(public App\Service\*->*(*))')]
    public function measure(MethodInvocation $invocation): mixed
    {
        $start = hrtime(true);
        try {
            return $invocation->proceed();
        } finally {
            $this->logger->debug($invocation . ' took ' . (hrtime(true) - $start) . ' ns');
        }
    }

    #[AfterThrowing('execution(public App\Service\*->*(*))')]
    public function logFailure(MethodInvocation $invocation, \Throwable $exception): void
    {
        $this->logger->error($invocation . ' failed: ' . $exception->getMessage());
    }
}
```

## Joinpoints

| Joinpoint                                     | Main methods |
|-----------------------------------------------|--------------|
| `MethodInvocation` (dynamic and static)       | `getThis()`, `getScope()`, `getMethod()`, `getArguments()`, `setArguments()`, `proceed()` |
| `FunctionInvocation`                          | `getFunction()`, `getArguments()`, `setArguments()`, `proceed()` |
| `FieldAccess`                                 | `getThis()`, `getField()`, `getAccessType()`, `getValue()`, `getValueToSet()`, `proceed()` |
| `ConstructorInvocation`                       | `getConstructor()`, `getArguments()`, `getThis()` (`null` before the object exists), `proceed()` |

The joinpoints declare `@template` types, so PHPStan and IDEs know the types of `getThis()` and `proceed()`, e.g.
`MethodInvocation<OrderService, Order>`.

### Inherited methods

An advice runs once per method execution, however many classes of the hierarchy are woven. A method that a woven
class only inherits is intercepted by the nearest woven ancestor the pointcut matches there (up to the class
declaring the method); the subclass inherits that interceptor and overrides nothing. When no such ancestor exists,
as for a parent class outside of `includePaths` or one the pointcut does not match, the subclass intercepts the
inherited method itself.

### Limitations

- **Returning by reference.** A method or function declared `function &name()` can not be intercepted: joinpoints
  and advices return values, so the caller would get a copy instead of the reference. Weaving one fails with a
  `WeavingException`; exclude such methods from a broad pointcut with `&& !matchReturningByReference()`.
- **Trait methods with `#[\Override]`.** A method that a class imports from a trait and that carries `#[\Override]`
  can not be intercepted in that class: PHP copies the attribute to the private alias the proxy calls, which
  overrides nothing. Weaving one fails with a `WeavingException`; exclude trait methods from the pointcut with
  `&& !matchInherited()`, exclude only that method (`&& !execution(public Foo->hello(*))`), or remove
  `#[\Override]` from the trait. To intercept the method anyway, advise the trait itself
  (`execution(public HelloTrait->hello(*))`): the trait is woven, which works with `#[\Override]`, and the advice
  applies in every class using the trait. Trait methods that a class inherits from its parent class are not
  affected.
- **Generators.** For a method that contains `yield`, the advice runs when the method is called and
  `proceed()` returns the `Generator` object. The advice does not see the yielded values, which are produced later,
  while the caller iterates.
- **Arguments.** `getArguments()` lists the arguments by position. A by-reference variadic parameter
  (`&...$values`) is passed to the original method by value.
- **`#[\SensitiveParameter]` in stack traces.** The proxy keeps the attribute, and the framework frames that carry
  the arguments as an array (the joinpoint `__invoke()`, the generated `__initialization()` and the rewritten
  `new`) hide them. Two internal functions between the joinpoint and the original method can not:
  `ReflectionMethod::invokeArgs()` for instance methods and constructors and `forward_static_call_array()` for
  static methods. Their frames in `Throwable::getTrace()` still hold the argument array, which the text form of the
  trace prints as `Array`. Error trackers that collect frame arguments see it; with `zend.exception_ignore_args=On`
  (the production default) no frame has arguments.
- **`strict_types` of function proxies.** The proxies of intercepted functions are generated with
  `declare(strict_types=1)`, one file per namespace; the arguments are coerced by the calling file's mode before
  the proxy is entered.

## Property interception

`access(...)` pointcuts intercept reads and writes of instance properties through native PHP 8.4 property hooks.
For a write, `proceed()` returns the value that is stored, so an Around advice can change it:

```php
use Go\Aop\Intercept\FieldAccess;
use Go\Aop\Intercept\FieldAccessType;

#[Around('access(public App\Entity\User->email)')]
public function normalizeEmail(FieldAccess $access): mixed
{
    if ($access->getAccessType() === FieldAccessType::Write) {
        return strtolower($access->proceed());
    }

    return $access->proceed();
}
```

## Introductions

`#[DeclareParents]` on a property of the aspect adds an interface and a trait implementing it to the matching
classes:

```php
use Go\Lang\Attribute\DeclareParents;

#[DeclareParents('within(App\Model\*)', interfaceName: \JsonSerializable::class, traitName: JsonSerializableTrait::class)]
protected null $jsonSerializable;
```

## Function interception

`execution(App\Service\file_get_contents(*))` intercepts calls of
`file_get_contents()` from code in the `App\Service` namespace that calls the function without a leading backslash.
The advice receives a `FunctionInvocation`.

## Object creation

`initialization(App\Model\Order)` intercepts `new Order(...)` in woven files. The advice receives a `ConstructorInvocation`. `staticinitialization(App\Model\*)` runs once, after the class
is loaded.

## Registering aspects

Aspects are services of the aspect container. Register them in `configureAop()` of your kernel, preferably as
deferred services:

```php
protected function configureAop(AspectContainer $container): void
{
    $container->addLazyService(ServiceAspect::class, static fn() => new ServiceAspect(new NullLogger()));
}
```
