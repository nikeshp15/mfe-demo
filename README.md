# MfeDemo

Module Federation demo - micro frontend

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.0.3.

## Development

create workspace

```bash
ng new mfe-demo --create-application=false
```

create shell

```bash
ng generate application shell --standalone --routing
```

create dashboard

```bash
ng generate application dashboard --standalone --routing
```

install native-federation

```bash
npm install @angular-architects/native-federation
```

Add shell as dynamic host

```bash
ng add @angular-architects/native-federation --project shell --type dynamic-host
```

configure `projects/shell/public/federation.manifest.json` file for remote entries
file name can be anything

just add it in main.ts in initFederation

create dashboard as remote module

```bash
ng add @angular-architects/native-federation --project dashboard --type remote
```

serve using

```bash
ng serve shell
```

```bash
ng serve dashboard
```
