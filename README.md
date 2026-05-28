# Practice 10 — CI + Deployment

Node.js workshop solutions for environment configuration, GitHub Actions CI, and production hardening.

---

## Виконані вправи

| # | Назва | Файл |
|---|---|---|
| 31 | ENV CONFIG | `env_config.js` |
| 33 | GITHUB ACTIONS | `.github/workflows/autograde.yml` |
| 35 | PRODUCTION HARDENING | `production_hardening.js` |

---

## Запуск рішень

### 31 — ENV CONFIG

```bash
# Звичайний запуск
node env_config.js

# З явним портом через змінну середовища
$env:PORT=3000; node env_config.js
```

Перевірка:
```bash
curl http://localhost:3000/
```

---

### 33 — GITHUB ACTIONS

Файл `.github/workflows/autograde.yml` не запускається локально —
він автоматично виконується у GitHub після кожного `push` або `pull_request`.

Щоб активувати:
```bash
git add .github/workflows/autograde.yml
git commit -m "add CI workflow"
git push
```

Переглянути результат: вкладка **Actions** у вашому GitHub репозиторії.

---

### 35 — PRODUCTION HARDENING

```bash
# Звичайний запуск
node production_hardening.js

# З явним портом
$env:PORT=3000; node production_hardening.js
```

Перевірка ендпоінтів:
```bash
curl http://localhost:3000/health
# {"ok":true}

curl http://localhost:3000/boom
# Internal Server Error  (status 500)

curl -X OPTIONS http://localhost:3000/health -i
# status 204
```

---

## Верифікація через воркшоп

```bash
# Запуск воркшопу
npx eu-node-basics-workshop

# Або якщо встановлено глобально
eu-node-basics
```