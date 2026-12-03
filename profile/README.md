<p align="center">
  <img src="https://raw.githubusercontent.com/elemento-java/assets/main/elemento.svg" alt="Elemento" width="160">
</p>

<h3 align="center">Type-safe builders and helpers for building web UIs in Java with GWT and J2CL</h3>

<p align="center">
  <a href="https://elemento-java.github.io/">Documentation</a> ·
  <a href="https://elemento-java.github.io/apidocs/">API docs</a> ·
  <a href="https://elemento-java.github.io/samples/">Samples</a> ·
  <a href="https://central.sonatype.com/namespace/org.jboss.elemento">Maven Central</a>
</p>

---

Elemento makes working with [Elemental2](https://github.com/google/elemental2) simple and fun:

- 🧱 **Builder API**: create HTML, SVG and MathML elements with a fluent, type-safe API
- 🎯 **Event handlers & selectors**: typed DOM events and CSS selectors
- 🌳 **DOM helpers**: find, iterate and manipulate the DOM tree, attach/detach observers
- 🧭 **Router**: slash-based routing with parameters and async loaders
- 🔀 **Flow**: run async tasks in parallel, in sequence, or while a condition holds
- 🌍 **Intl & logging**: the JavaScript Intl API and a thin `console` logger
- ⚡ **GWT & J2CL**: works with both, with minimal dependencies

```xml
<dependency>
    <groupId>org.jboss.elemento</groupId>
    <artifactId>elemento-core</artifactId>
    <version>2.6.0</version>
</dependency>
```

```java
import static org.jboss.elemento.Elements.*;
import static org.jboss.elemento.InputType.checkbox;

HTMLElement list = ul().css("todo-list")
        .add(li().add(input(checkbox)).add(label().text("Learn Elemento")))
        .add(li().add(input(checkbox)).add(label().text("Build something great")))
        .element();
```

## Repositories

| Repository | Description |
|---|---|
| [elemento](https://github.com/elemento-java/elemento) | The library: core, router, flow, logger, intl, SVG and MathML |
| [elemento-java.github.io](https://github.com/elemento-java/elemento-java.github.io) | Documentation site |

## Built with Elemento

- [PatternFly Java](https://github.com/patternfly-java/patternfly-java): a Java implementation of PatternFly
- [HAL](https://github.com/hal): the WildFly management console

## Get involved

Questions, ideas or bugs? Open an [issue](https://github.com/elemento-java/elemento/issues) or start a
[discussion](https://github.com/elemento-java/elemento/discussions). Contributions are welcome. See
[CONTRIBUTING](https://github.com/elemento-java/elemento/blob/main/CONTRIBUTING.md).

<sub>Licensed under the Apache License 2.0.</sub>
