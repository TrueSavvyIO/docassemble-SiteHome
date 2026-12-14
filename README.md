# docassemble.SiteHome

Site homepage for the joint venture of Community Legal Services and the Legal Aid Society of the Orange County Bar Association, Inc.

The interview is a single screen with no questions and no links to other interviews. Each
organization's name links to its own website.
It deliberately never says "welcome", since a greeting on a system's front page has been
cited as an argument that an intruder was invited in.

## Files

- `docassemble/SiteHome/data/questions/interview.yml`: the homepage screen.

## Making it the site homepage

Install the package on the server (Package Management, from GitHub or a ZIP), then add
this line to the server Configuration:

```yaml
default interview: docassemble.SiteHome:data/questions/interview.yml
```

Visitors to `/` are then redirected to this interview, with two exceptions documented in
the docassemble Configuration reference:

- If `root redirect url` is set, it takes precedence and this interview is not shown.
- A visitor who already has an interview in progress is returned to that interview instead.

## Author

Jenny Haggard, jenny.haggard@truesavvy.io
