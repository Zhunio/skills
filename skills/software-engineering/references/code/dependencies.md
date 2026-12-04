# Dependencies

Ask: does the caller need to choose this? If yes, inject it. If no, keep it
inside.

## Inject what varies

### Without it

```ts
class DailyReport {
  send() {
    const mailer = new SmtpMailer("smtp.company.com", 587);
    mailer.send(this.build());
  }
}
```

Every test sends a real email. Switching to Slack means editing the report.

### With it

```ts
class DailyReport {
  constructor(private mailer: Mailer) {}

  send() {
    this.mailer.send(this.build());
  }
}

new DailyReport(new SmtpMailer("smtp.company.com", 587));   // production
new DailyReport(testMailer);                                // tests check the message
```

How the report is delivered varies, so the caller chooses it.

## Keep internals inside

### Without it

```ts
new DailyReport(mailer, {
  formatter: new HtmlFormatter(),
  dateFormat: "MM/DD/YYYY",
  template: "templates/daily.html",
});
```

Every caller must know how the report formats itself.

### With it

```ts
new DailyReport(mailer);
```

Formatting never varies between callers, so the report owns it.
