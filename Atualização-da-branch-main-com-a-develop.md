## Caso não possua as branches `develop` e `main`

```sh
git fetch origin main
git checkout main

git fech origin develop
git checkout develop
```

## Atualize a `develop`

```sh
git checkout develop
git pull origin develop
```

## Atualize a `main`

```sh
git checkout main
git pull origin main
```

## Realize o `merge` na `main`

```sh
git merge develop
```