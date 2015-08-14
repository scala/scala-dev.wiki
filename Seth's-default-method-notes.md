(I haven't yet read and absorbed everything that's been written and done
on this topic so far, so some of this is probably redundant with other
sources...)

## status in M2

for M2, Lukas introduced
src/library/scala/runtime/java8/JFunction0.java and friends which are
SAM function interfaces (annotated @FunctionalInterface).  that's how
the M2 announcement was able to claim "Scala 2.12 emits closures in
the same style as Java 8".

as Lukas wrote, "For each lambda the compiler generates a method
containing the lambda body. At runtime, this method is passed as an
argument to the LambdaMetaFactory provided by the JDK, which creates a
closure object [...] the compiler does not generate an anonymous class
for each lambda anymore"

the promotion of lambdas to methods in the enclosing scope happens
in the new `delambdafy` phase, which (as `-Xshow-phases` shows).
but `uncurry` is involved as well, because it so happens that the
uncurry phase does a bunch of other stuff besides just remove
multiple argument lists.

## work done on Jason's branch

branch name: retronym-topic/indylambda-function1-defaults
diffs: `git diff 7a09dcf^`

the Java sources for JFunction were eliminated; instead, equivalent
code is generated directly by the compiler.  this was done by adding
new code to Mixin.  it works on all traits including the FunctionN
traits.

## what's next?

when compiling trait T, in the bodies of the default methods in T,
instead of just forwarding to implementation methods in the
implementation class T$class, put the real body in.

once that's done (and once we've dealt with super accessors and field
initializers, too) the implementation classes will no longer be in
use, and we can rip out all of the code that generates them ("perhaps
[not until] after bootstrapping dependencies like partest", Jason
notes)

let's try it! I should drive.

## major issues

### initialization for fields?

in the current trait initialization scheme, the code that initializes
fields is a static method (called `$init$`) in the implementation
class.

before we can get rid of the implementation classes, we'll need to put
that code elsewhere. it seems like we should be able to put it in the
interface instead.  it won't be static anymore, so it'll need to look
a little different since it will operate on an implicit this rather
than an explicitly passed one.

(we can keep in mind that the Dotty scheme for initialization also
exists and that we could jump over to that if we wanted, if it would
get us out of some bind?  or just to be binary compatible with Dotty,
though that's purely a would-be-nice goal)

### super accessors

we don't know what `super` is in a trait until the linearization order
is known, which happens when the trait gets mixed into a class.

currently this is done by adding super accessor methods to the
implementation class, so e.g. if you compile

    trait T1 { def x = 3 }
    trait T2 extends T1 { override def x = super.x + 1 }

in T2 we see:
    public abstract int T2$$super$x();

and in T2$class we see:

    invokeinterface ...  // InterfaceMethod T2.T2$$super$x:()I

so then if we compile:

    class C extends T2

in C we see:

    public int $line4$$read$T2$$super$x();
         0: aload_0
         1: invokestatic  #15                 // Method T1$class.x:(LT1;)I
         4: ireturn

since the implementation class is being eliminated, in the body
of C.T2$$super$x we must replace `invokestatic ... T1$class.x`
with `invokespecial T1.x`

in looking to see what Dotty does, I found this bug https://github.com/lampepfl/dotty/issues/756
that we should add to our own arsenal of test cases

## lesser issues

### support specialization

### toString

Java doesn't allow default default implementations of methods
defined on Object, e.g. toString.

presumably that's a Java limitation and not a JVM limitation, though?
(I wrote down that Martin tried it and found the JVM didn't care, but
we should double check that.)
if it's a JVM limitation then (as Adriaan said) "we'll likely have to
name mangle toString in the interface and override in the class"

the reason for the limitation in Java is that something defined in a class
always takes precedence over a default method, so the default method
would never be used.

assuming the JVM doesn't prohibit it, that still leaves us free to
generate the default method, it just won't be called unless we generate
a forwarder that explicitly calls it, at the time we compile a class
that mixes in the trait. that's fine, we can do that.

(if somebody implements the trait from Java, they'll miss out.
do we care? should we make the code in the method callable somehow
for them, under a different name than `toString` I guess?)

## plan of action

### background on phases

relevant: Erasure, AddInterfaces, Mixin.

       erasure  14  erase types, add interfaces for traits
         mixin  20  mixin composition
    delambdafy  22  remove lambdas

Erasure re-typechecks the program under the JVM type system,
accounting for things like boxing (incl. void vs. Unit), arrays,
instanceof, etc.  and it generates generic signatures.

Erasure calls AddInterfaces, which is the thing that splits traits
into interfaces and implementation classes.  it's not really clear why
it happens during Erasure.

in Jason's code currently, he added code to Mixin that puts bodies
back in the abstract methods in the interface.  once we stop removing
the original bodies in the first place, we ought to be able to get rid
of that code.

### regular trait methods

1. find:
    * the code that fills in the bodies of the forwarder methods
      in the interface
    * the code that adds the implementation methods to the
      implementation class

before AddInterfaces runs, the code is in the right place, so
we should be able to just remove or disable the code that moves
it to the implementation class.

the INTERFACE flag, which currently is true only for pure interface
traits, will now become true for all traits (and could therefore
actually go away)

seems like there's a good chance that we can:
* revert Jason's Mixin changes
* completely delete AddInterfaces

issue: getters and setters for trait fields seem to be handled
specially. there is code in Mixin for this, addLateInterfaceMembers.

## what we finished Tuesday

Adriaan basically just ripped out AddInterfaces entirely and did
some minor fixup work on the results to get it emitting correct
code for this example:

input code:

    trait T {
      def x: Int = 3
      def y: String
    }

    object O extends T {
      val y = "2"
      def main(args: Array[String]): Unit = {
        println(x + y)
      }
    }

resulting bytecode:

    public interface T {
        default public int x() {
            return 3;
        }

        public String y();

        default public void $init$() {
        }
    }

result when run:

    32

so yay. but this is just a `def`, it will still be tricky to handle
fields, super, etc.