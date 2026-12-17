# Лабораторийн ажил 8: Тасралтгүй интеграци (CI)

Тохиргоо: [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)

`main`, `develop` руу push хийхэд болон `main` руу Pull Request нээхэд ажиллана.

| Job | Алхам |
|---|---|
| `lint` | `pnpm lint`, `pnpm typecheck`, `pnpm format:check` |
| `test` | `pnpm test:server`, `pnpm test:coverage` (доод хязгаар 80%), coverage тайлан хадгалах |
| `security-scan` | `pnpm audit --audit-level=high`: high/critical эмзэг багц байвал унана (`test`-ийн дараа) |
| `build` | `pnpm build` (`lint`, `test`, `security-scan` тэнцсэний дараа) |
| `notify` | Аль нэг job унавал имэйл илгээх |

## GitHub дээр тохируулах (репогийн админ хийнэ)

Settings → Secrets and variables → Actions:

- Secret `EMAIL_USERNAME`: илгээгч Gmail хаяг.
- Secret `EMAIL_PASSWORD`: Gmail app password (жинхэнэ нууц үг биш).
- Variable `NOTIFY_EMAIL` (заавал биш): хүлээн авагч.

Secret тохируулаагүй бол имэйлийн алхам алгасагдана.

## Шалгасан байдал

**GitHub дээр:** `otgonerdn/RENTX` fork-ийн `develop` салбарт push хийхэд CI ажиллаж
амжилттай болсон: [CI #1](https://github.com/otgonerdn/RENTX/actions/runs/49982350263)
(commit `b09b929`, нийт 53 секунд).

| Job | Үр дүн | Хугацаа |
|---|---|---|
| lint | ✔ | 18 сек |
| test | ✔ (frontend 175 тест) | 25 сек |
| build | ✔ | 24 сек |
| notify | алгассан (бусад job унаагүй) | 0 сек |

Мөн цэвэр хуулбар дээр Node 22-оор бүх алхмыг локалаар ажиллуулж тэнцсэн
(серверийн 58, frontend-ийн 175 тест).

**Аюулгүй байдлын сканы дараа:** [CI #2](https://github.com/otgonerdn/RENTX/actions/runs/49987160244)
(commit `a1e56b6`, `develop`) амжилттай, нийт 1 мин 15 сек: test, lint, security-scan (10 сек),
build ногоон, notify алгассан.

**Туршаагүй:** унасан үед имэйл илгээх алхам (secret тохируулаагүй, job унаагүй).
Эх репо `Programming-process/RENTX` дээр Actions ажиллаагүй байгаа.

**Аюулгүй байдлын скан:** `security-scan` job-ыг нэмсэн. Нэмэхийн өмнө `pnpm audit` 20
эмзэг байдал (1 critical, 8 high) олсон, бүгд dev хэрэгсэлд (`vite`, `vitest`, `jsdom`,
`postcss`, `ws`...) байсан, production хамаарал цэвэр байсан. `vite`, `vitest`,
`@vitest/coverage-v8` болон бусдыг шинэчилж, `package-lock.json`, `pnpm-lock.yaml`-ийг
синхрончилсны дараа `npm audit`, `pnpm audit` хоёулаа 0 эмзэг байдал үзүүлнэ.
Шинэ advisory гарвал энэ job унаж, `notify` имэйл илгээнэ.

Нэмэлт даалгавар (Slack мэдэгдэл, deploy preview, өөрчлөгдсөн файлаар matrix) хийгээгүй:
Slack webhook, deploy орчин шаардлагатай.
