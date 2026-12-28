# Chapter 1 · Getting started

**Project:** a console "sign" at the entrance of Mesozoic Eden that prints a welcome, opening hours and a safety message.

## Coming from TypeScript / Go

- **Class name = file name.** A `public class MesozoicEdenSign` must live in `MesozoicEdenSign.java`. TS and Go don't tie file names to types.
- **Everything lives in a class.** No top-level functions like in TS or Go; even the entry point is a method on a class.
- **`public static void main(String[] args)`** is Java's `func main()`. It's `static` because the JVM calls it before any object exists.
- **Two steps to run.** `javac` compiles to bytecode (`.class`), then `java` runs it on the JVM. Go builds a native binary per OS; Java ships one bytecode that runs anywhere a JVM exists ("write once, run anywhere").
- **Garbage collected**, like Go and JS. No manual memory management.

## Run it

```bash
cd ch01-getting-started/src
javac MesozoicEdenSign.java   # creates MesozoicEdenSign.class
java MesozoicEdenSign         # runs it on the JVM
```

Or open the file in IntelliJ and press the green ▶ next to `main`.
