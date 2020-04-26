# How to use pass on your laptop

## Genegate a password

Create a password for your gmail: (the 10 is the number of characters you want your password to have)

```bash
pass generate gmail 10
```

## Genegate a password inside a folder

Create a password inside a folder called banks

```bash
pass generate banks/wells-fargo 12
```

## View a password

View the gmail password

```bash
pass gmail
```

You will be asked for your password. type it and you should see your gmail's password in the terminal:

```bash
t61\A3'L2;
```

## View names of all passwords

View all entries:

```bash
pass
```

You should see something like this:

```bash
Password Store
└── gmail
```

## Delete a password

Delete the gmail password

```bash
pass rm gmail
```
