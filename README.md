# Oleksandra Tyshchenko — DevOps Portfolio

Привіт! Я Олександра, студентка Чернівецького національного університету імені Юрія Федьковича.
У цьому репозиторії зібрано мої роботи з курсу DevOps 2026: від налаштування робочого
середовища до розгортання, моніторингу й безпеки розподіленого застосунку.

## Професійна мета

Стати DevOps / Platform-інженеркою, яка будує для команд розробки зручний і надійний шлях
від коміту до продакшену: автоматизовані конвеєри, відтворювана інфраструктура, прозорий
моніторинг і безпека, вбудована в процес, а не додана в кінці.

## Технології

| Напрям | Вже знаю | Планую вивчити |
|---|---|---|
| Системи контролю версій | Git, GitHub | GitHub rulesets, trunk-based development |
| Мови | Python, JavaScript | Bash-скриптинг на рівні автоматизації, Go |
| Контейнери | Docker (базово) | Docker Compose, багатоетапні збірки, Kubernetes |
| CI/CD | — | GitHub Actions |
| Інфраструктура як код | — | Terraform / OpenTofu |
| Хмари / PaaS | — | Render / Fly.io, базові сервіси AWS |
| Моніторинг | — | Prometheus, Grafana, Loki |
| Безпека | — | Trivy, Dependabot, сканування секретів |
| ОС | Windows, базово Linux | Адміністрування Linux, мережі |

## План розвитку на рік

| Період | Ціль |
|---|---|
| Жовтень – грудень 2026 | Курс DevOps: Git workflow, CI, контейнеризація (Лаб. 1–5) |
| Січень – березень 2027 | Оркестрація, IaC, моніторинг, DevSecOps (Лаб. 6–10), фінальний проєкт |
| Квітень – червень 2027 | Поглиблено Kubernetes, підготовка до сертифікації CKAD |
| Липень – вересень 2027 | Pet-проєкт з повним циклом у хмарі; стажування / junior-позиція DevOps |

## Роботи курсу

| № | Тема | Статус |
|---|---|---|
| [Лаб. 1](lab-01/) | Середовище та професійний Git workflow | ✅ |
| [Лаб. 2](lab-02/) | Командна робота з Git · [довідник](handbook/) | ✅ |
| [Лаб. 3](lab-03/) | Власний DevOps-інструментарій | ✅ |
| [Лаб. 4](lab-04/) | Застосунок і безперервна інтеграція · [API](https://github.com/tyshchenkooleksandra-hue/wishlist-api) · [UI](https://github.com/tyshchenkooleksandra-hue/wishlist-ui) | ✅ |
| [Лаб. 5](lab-05/) | Контейнеризація · [API](https://github.com/tyshchenkooleksandra-hue/wishlist-api/pkgs/container/wishlist-api) · [UI](https://github.com/tyshchenkooleksandra-hue/wishlist-ui/pkgs/container/wishlist-ui) | ✅ |
| [Лаб. 6](lab-06/) | Розподілений деплой на PaaS | ⏳ |
| [Лаб. 7](lab-07/) | Оркестрація контейнерів | ⏳ |
| [Лаб. 8](lab-08/) | Інфраструктура як код | ⏳ |
| [Лаб. 9](lab-09/) | Моніторинг розподіленого застосунку | ⏳ |
| [Лаб. 10](lab-10/) | Практики DevSecOps | ⏳ |
| [Фінал](final/) | Фінальний проєкт | ⏳ |

## Як влаштований репозиторій

- `main` захищена ruleset-ом: зміни лише через pull request, лінійна історія, без force-push і видалення.
- Налаштування репозиторію описані кодом у [`repo-config/`](repo-config/) і застосовуються
  скриптом [`scripts/apply-repo-config.sh`](scripts/apply-repo-config.sh).
- Задачі ведуться на дошці GitHub Projects (Backlog → In Progress → Review → Done).

## Контакти

- GitHub: [@tyshchenkooleksandra-hue](https://github.com/tyshchenkooleksandra-hue)
- Email: [tyshchenko.oleksandra@chnu.edu.ua](mailto:tyshchenko.oleksandra@chnu.edu.ua)
- LinkedIn: _додати посилання_

---

Ліцензія: [MIT](LICENSE)
