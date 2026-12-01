# Машина Кузьміна / The Kuzmin Machine

* **Версія:** 0.9.0
* **Дата:** 2026-12-01
* **Тип WP:** Guide

> **Мови / Languages:** [Українська](#український-огляд) · [English](#english-overview)

---

## Український огляд

### Що таке Машина Кузьміна (МК)

**Машина Кузьміна (МК)** — реактивна не-фон-нейманівська обчислювальна модель і проєктно-інженерна платформа без глобального лічильника команд (*Program Counter*). Замість послідовного опитування пам’яті за командами центрального процесора обчислення в МК будуються навколо **концептів** — адресованих одиниць пам’яті зі станом:

* **Концепт** об’єднує типізоване значення, явний стан невизначеності `_` (замість магічних нулів чи `null`), безпобічні **предикатні умови** (події) та **підписки** (реакції);
* **А-схема (А-ритм)** задає обчислення як топологічний граф подій і підписок без імперативних циклів `for`/`while`;
* **«Велика Крапка» (`•`)** розмежовує фази звернення до концепту (пре-підписка → базова операція читання/запису → пост-підписка).

Цей репозиторій об’єднує первинні концептуальні дослідження, формальний аналіз, мови **KPOL / EKPOL**, Go-інструментарій (**`kpolc`**, **`VMK`**), RTL-прототипи для ПЛІС і результати апаратних випробувань.

### Ключові напрями та результати

* **Публікації та формальний аналіз (`Articles/`):** зведений науково-інженерний огляд ([UA](Articles/Kuzmin-Machine-Overview.md) · [EN](Articles/Kuzmin-Machine-Overview-EN.md)), порівняння з класичними парадигмами ([UA](Articles/Similar_Machines_to_KM.md) · [EN](Articles/Similar_Machines_to_KM-EN.md)) та зіставлення з SystemVerilog/SVA ([UA](Articles/KPOL-vs-SystemVerilog.md) · [EN](Articles/KPOL-vs-SystemVerilog-EN.md)).
* **Мови та компіляція (`Engineering/sw/kpol-go/`):** декларативні профілі `KPOL` / `EKPOL` → компілятор `kpolc` → бінарний `BRAM`-образ для ПЛІС, безцикловий `C99` (`--emit-c99`) та формальні сертифікати `Z3`.
* **Емуляція та налагодження (`Engineering/sw/vmk-go/`):** крос-платформний двомодовий Go-емулятор `VMK` (`conceptual` та `bram64`) із 4-панельним TUI-дебагером.
* **Апаратна реконструкція на ПЛІС (`Engineering/hw/`):** синтез відкритим стеком `OpenXC7` для `PYNQ-Z1` (`XC7Z020`): реактивний шлюз `CFG-R` (`10..20 нс`), програмований BRAM-конвеєр `CFG-P` (`80 нс` / 8 тактів на ядро), двобанковий `CFG-P-HA` (`100.69 МГц`, гаряче перемикання без простою) та багатоядерні кластери `N = 2, 4, 8`.

### Навігація

| Розділ | Що знайдете |
|---|---|
| [Articles](Articles/README.md) | Зведений огляд (UA/EN), порівняльні дослідження та статті про МК і `KPOL`/`EKPOL`. |
| [Research](Research/README.md) | Дослідницькі питання, першоджерела автора, формальні моделі та межі доказовості. |
| [Engineering](Engineering/README.md) | Вимоги, специфікації, RTL, програмна реалізація (`kpolc`, `VMK`), валідація та HIL. |
| [Project](Project/README.md) | Політики проєкту, реєстри, простежуваність, оцінка TRL та шаблони. |
| [AUTHORS](AUTHORS.md) · [LICENSE](LICENSE) · [NOTICE](NOTICE) | Авторство (М. Ю. Кузьмін — автор концепції; М. М. Федчик — інженерна реконструкція), ліцензія та атрибуція. |

### Швидкий старт і перевірки

Команди виконуються з кореня репозиторію:

```bash
(cd Engineering/sw/vmk-go && go test -v ./...)
(cd Engineering/sw/kpol-go && go test ./...)
python3 -m pytest -q
python3 Project/tools/check_links.py
python3 Project/tools/check_wp_documents.py
bash Engineering/hw/scripts/run_open_flow.sh
```

Для програмних тестів потрібні Python 3, `pytest` і GCC; для RTL — Icarus Verilog, Verilator та Yosys; для формальних перевірок — Z3, `yosys-smtbmc` і `yosys-abc`. Фізичний HIL запускають окремо за [RUNBOOK](Engineering/hw/RUNBOOK.md).

### Авторство, ліцензія та обмеження

Автор концепції — Михайло Ювеналійович Кузьмін; інженерні специфікації, формальний аналіз та реалізації описано в [AUTHORS](AUTHORS.md) та [NOTICE](NOTICE). **Проєкт пропрієтарний, не open source** — умови використання визначає [LICENSE](LICENSE). Поточний рівень готовності апаратних і програмних артефактів відповідає **TRL 3** (дослідницький прототип, див. [паспорт TRL](Project/assessments/trl/report.md) та [позицію щодо стандартів](Project/policies/standards-position.md)).

---

## English Overview

### What Is the Kuzmin Machine (KM)?

**The Kuzmin Machine (KM)** is a reactive, non-von Neumann computational model and hardware-software research platform without a global Program Counter (*PC*). Instead of sequentially fetching instructions from passive memory, computation in the KM is organized around **concepts**—addressed stateful memory units:

* A **Concept** unifies a typed data value, an explicit uninitialized/undefined state `_` (avoiding magic zeros or `null`), side-effect-free **predicate conditions** (events), and **subscriptions** (reactions);
* The **A-scheme (A-rhythm)** expresses execution as a topological graph of events and subscriptions without imperative `for`/`while` loops;
* The **"Big Dot" (`•`)** separates addressing phases (pre-subscription → base read/write → post-subscription).

This repository brings together the primary conceptual studies, formal analysis, **KPOL / EKPOL** domain-specific languages, Go tooling (**`kpolc`**, **`VMK`**), FPGA RTL prototypes, and hardware testbench results.

### Key Highlights & Repository Artifacts

* **Publications & Formal Analysis (`Articles/`):** consolidated scientific-engineering monograph ([EN](Articles/Kuzmin-Machine-Overview-EN.md) · [UA](Articles/Kuzmin-Machine-Overview.md)), taxonomic comparison with classical paradigms ([EN](Articles/Similar_Machines_to_KM-EN.md) · [UA](Articles/Similar_Machines_to_KM.md)), and comparison with SystemVerilog/SVA ([EN](Articles/KPOL-vs-SystemVerilog-EN.md) · [UA](Articles/KPOL-vs-SystemVerilog.md)).
* **Languages & Compilation (`Engineering/sw/kpol-go/`):** `KPOL` / `EKPOL` → Go compiler `kpolc` → FPGA `BRAM` binary image, loop-free `C99` (`--emit-c99`), and `Z3` formal verification certificates.
* **Emulation & Debugging (`Engineering/sw/vmk-go/`):** cross-platform dual-mode Go emulator `VMK` (`conceptual` and `bram64`) with a 4-pane TUI debugger ([User's Guide](Engineering/guides/vmk-users-guide.md)).
* **FPGA Hardware Reconstruction (`Engineering/hw/`):** open-source `OpenXC7` flow targeting `PYNQ-Z1` (`XC7Z020`): autonomous reactive gate `CFG-R` (`10..20 ns`), programmable BRAM pipeline `CFG-P` (`80 ns` / 8 cycles per core), dual-bank `CFG-P-HA` (`100.69 MHz`, zero-stall hot rule swap), and `N = 2, 4, 8` many-core clusters.

### Authorship, License & Readiness

Concept author: Mykhailo Yuvenaliiovych Kuzmin; engineering specifications, formal analysis, and implementations are attributed in [AUTHORS](AUTHORS.md) and [NOTICE](NOTICE). **This project is proprietary, not open source** — see [LICENSE](LICENSE) for terms. Verified prototypes correspond to **TRL 3** (research prototype; see [TRL assessment](Project/assessments/trl/report.md)).

---

## Абревіатури та глосарій

WP — Work Product; CME — Concept Micro-Engine; BRAM — блокова пам’ять FPGA; RTL — опис цифрової логіки (*Register-Transfer Level*); HIL — перевірка з фізичним обладнанням (*Hardware-in-the-Loop*); TRL — рівень технологічної готовності (*Technology Readiness Level*).
