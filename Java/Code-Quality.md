# Java Code Quality

---

## Tools

| Tool | Purpose | Runs In |
|------|---------|---------|
| **Checkstyle** | Style rules (formatting, naming, structure) | Build + IDE |
| **SpotBugs** | Static analysis for bug patterns | Build + CI |
| **PMD** | Code smell detection | Build + CI |
| **SonarQube / SonarCloud** | Comprehensive quality gate | CI |
| **ArchUnit** | Architecture rule enforcement | Test suite |
| **Dependency-Check** | CVE scanning of dependencies | CI |

---

## Checkstyle

Use the **Google Java Style** configuration as the base.

```xml
<!-- checkstyle.xml excerpt — key rules -->
<module name="Checker">
    <module name="TreeWalker">
        <!-- Naming -->
        <module name="TypeName"/>           <!-- UpperCamelCase -->
        <module name="MethodName"/>         <!-- lowerCamelCase -->
        <module name="ConstantName"/>       <!-- UPPER_SNAKE_CASE -->
        <module name="LocalVariableName"/>

        <!-- Formatting -->
        <module name="WhitespaceAround"/>
        <module name="NeedBraces"/>         <!-- Always use braces -->
        <module name="EmptyBlock"/>

        <!-- Complexity -->
        <module name="CyclomaticComplexity">
            <property name="max" value="10"/>
        </module>
        <module name="MethodLength">
            <property name="max" value="50"/>
        </module>
        <module name="ParameterNumber">
            <property name="max" value="5"/>
        </module>

        <!-- Imports -->
        <module name="UnusedImports"/>
        <module name="AvoidStarImport"/>
    </module>
    <!-- Line length -->
    <module name="LineLength">
        <property name="max" value="120"/>
    </module>
</module>
```

---

## SpotBugs

Key bug patterns to enforce:

| Bug Pattern | Description |
|-------------|-------------|
| `NP_NULL_ON_SOME_PATH` | Possible null dereference |
| `SQL_INJECTION` | SQL injection via string concat |
| `PREDICTABLE_RANDOM` | Using `java.util.Random` for security |
| `HARD_CODED_PASSWORD` | Password in source code |
| `EI_EXPOSE_REP` | Returning mutable internal field |
| `RCN_REDUNDANT_NULLCHECK` | Null check on non-null value |

```xml
<!-- pom.xml -->
<plugin>
    <groupId>com.github.spotbugs</groupId>
    <artifactId>spotbugs-maven-plugin</artifactId>
    <version>4.8.3.1</version>
    <configuration>
        <effort>Max</effort>
        <threshold>Low</threshold>
        <failOnError>true</failOnError>
    </configuration>
</plugin>
```

---

## ArchUnit — Architecture Rules

```java
@AnalyzeClasses(packages = "com.example.orderservice")
class ArchitectureTest {

    @ArchTest
    ArchRule domainHasNoExternalDependencies =
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat()
            .resideInAnyPackage(
                "..application..", "..adapter..", "..infrastructure..",
                "org.springframework..", "javax.persistence.."
            );

    @ArchTest
    ArchRule servicesShouldNotDependOnControllers =
        noClasses().that().resideInAPackage("..application.service..")
            .should().dependOnClassesThat()
            .resideInAPackage("..adapter.in.web..");

    @ArchTest
    ArchRule controllersShouldOnlyDependOnUseCases =
        classes().that().resideInAPackage("..adapter.in.web..")
            .should().onlyDependOnClassesThat()
            .resideInAnyPackage("..adapter.in.web..", "..application.port.in..", "java..", "org.springframework..");

    @ArchTest
    ArchRule noFieldInjection =
        noFields().should().beAnnotatedWith(Autowired.class)
            .because("Use constructor injection instead of field injection");
}
```

---

## Code Style Rules (Non-Tool)

### Always Use Braces

```java
// Good
if (condition) {
    doSomething();
}

// Bad
if (condition)
    doSomething();
```

### Prefer Constructor Injection

```java
// Good
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;
    private final CustomerNotifier notifier;
}

// Bad
@Service
public class OrderService {
    @Autowired
    private OrderRepository orderRepository;  // Field injection
}
```

### Limit Method Size and Complexity

- Methods longer than 30–50 lines should be split.
- Cyclomatic complexity > 10 must be refactored.
- Maximum 5 parameters — use a command/request object instead.

### Avoid Raw Types

```java
// Good
List<Order> orders = new ArrayList<>();

// Bad
List orders = new ArrayList();
```

### Use `var` Judiciously (Java 10+)

```java
// Good — type is obvious from the right-hand side
var orders = orderRepository.findAll();
var mapper = new OrderMapper();

// Bad — type is not obvious
var result = service.process(input);
```

---

## SonarQube Quality Gate (Minimum Thresholds)

| Metric | Gate Threshold |
|--------|---------------|
| Coverage (new code) | ≥ 80% |
| Duplicated lines (new code) | ≤ 3% |
| Maintainability rating | A |
| Reliability rating | A |
| Security rating | A |
| Security hotspots reviewed | 100% |

---

## Related
- [[Naming-Convention|Naming Convention]]
- [[Testing|Java Testing]]
- [[Clean-Architecture-Repo-Structure|Clean Architecture]]
