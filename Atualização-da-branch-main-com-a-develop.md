## 1. Caso não possua as branches `develop` e `main`

```sh
git fetch origin main
git checkout main

git fech origin develop
git checkout develop
```

## 2. Atualize a `develop`

```sh
git checkout develop
git pull origin develop
```

## 3. Atualize a `main`

```sh
git checkout main
git pull origin main
```

## 4. Realize o `merge` na `main`

```sh
git merge develop
```