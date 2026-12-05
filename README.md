<h1 align="center">Hector Garcia</h1>

<p align="center">
  <b>Backend Software Engineer</b> · Java & Spring Boot · Musician · Powered by coffee
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ghector6/"><img src="assets/social/linkedin.svg" alt="LinkedIn" height="28" /></a>
  <a href="mailto:ghectormus@gmail.com"><img src="assets/social/email.svg" alt="Email" height="28" /></a>
  <a href="https://github.com/ghector6"><img src="assets/social/github.svg" alt="GitHub" height="28" /></a>
</p>

```text
  :: ghector6 ::                         (v2027.0.0)
  Started AboutMeApplication · 5 endpoints mapped · status UP
```

```java
@RequestMapping("/me")
public interface AboutMeApi {

    @GetMapping              Profile       whoAmI();    // who I am
    @GetMapping("/stack")    Stack         stack();     // what I build with
    @GetMapping("/now")      Status        now();       // what I'm working on
    @GetMapping("/projects") List<Project> projects();  // what I've built
    @GetMapping("/contact")  Contact       contact();   // how to reach me
}
```

### `GET /me`

I build backend systems in Java. I'm driven by curiosity and continuous learning,
and I believe knowledge is most valuable when it's applied.
Outside of code, I'm a musician.

### `GET /me/stack`

<p>
  <img src="assets/stack/java.svg" alt="Java" height="28" />
  <img src="assets/stack/spring-boot.svg" alt="Spring Boot" height="28" />
  <img src="assets/stack/git.svg" alt="Git" height="28" />
  <img src="assets/stack/aws.svg" alt="AWS" height="28" />
  <img src="assets/stack/junit.svg" alt="JUnit 5" height="28" />
</p>

### `GET /me/now`

- **Focus:** backend engineering
- **Improving:** system design and software architecture
- **Learning:** data engineering

### `GET /me/projects`

- **[Guitar Practice Platform](https://github.com/ghector6/guitar-practice-platform)**: a data-driven platform for measuring and organizing guitar practice. It's moving from Excel and ETL pipelines to a Java app backed by SQL and Power BI.
- **Full Stack Application**: enterprise-grade Java / Spring Boot application. <!-- TODO: add repo link and one-line description -->
- **Data Dashboard**: analytics and business intelligence project. <!-- TODO: add repo link and one-line description -->

### `GET /me/contact`

```json
{
  "github":   "github.com/ghector6",
  "linkedin": "linkedin.com/in/ghector6",
  "email":    "ghectormus@gmail.com"
}
```

```text
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS: thanks for stopping by.
```
