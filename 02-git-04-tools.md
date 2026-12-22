# Домашнее задание «Инструменты Git»

Условие: [02-git-04-tools](https://github.com/netology-code/sysadm-homeworks/blob/devsys10/02-git-04-tools/README.md).

Репозиторий для анализа склонирован командой `git clone https://github.com/hashicorp/terraform.git` (полная история, без `--depth`).

## 1. Полный хеш и комментарий коммита `aefea`

- **Полный хеш:** `aefead2207ef7e2aa5dc81a34aedf0cad4c32545`
- **Комментарий:** `Update CHANGELOG.md`
- **Автор и дата:** Alisdair McDiarmid (`alisdair@users.noreply.github.com`), Thu Jun 18 10:29:58 2020 -0400

Как получено:

```text
$ git show --no-patch --format="Hash: %H%nAuthor: %an <%ae>%nDate: %ad%nSubject: %s" aefea
Hash: aefead2207ef7e2aa5dc81a34aedf0cad4c32545
Author: Alisdair McDiarmid <alisdair@users.noreply.github.com>
Date: Thu Jun 18 10:29:58 2020 -0400
Subject: Update CHANGELOG.md
```

## 2. Тег для коммита `85024d3`

- **Тег:** `v0.12.23` (полный хеш коммита: `85024d3100126de36331c6982bfaac02cdab9e76`)

Как получено:

```text
$ git tag --points-at 85024d3
v0.12.23

$ git show --no-patch --decorate=full 85024d3
commit 85024d3100126de36331c6982bfaac02cdab9e76 (tag: refs/tags/v0.12.23)
Author: tf-release-bot <terraform@hashicorp.com>
Date:   Thu Mar 5 20:56:10 2020 +0000

    v0.12.23
```

## 3. Родители коммита `b8d720`

- **Количество родителей:** **2** (это merge-коммит `Merge pull request #23916 from hashicorp/cgriggs01-stable`).
- **Хеши родителей:**
  1. `56cd7859e05c36c06b56d013b55a252d0bb7e158` (`b8d720^1`)
  2. `9ea88f22fc6269854151c571162c5bcf958bee2b` (`b8d720^2`)

Как получено:

```text
$ git show --no-patch --format="Hash: %H%nParents: %P%nSubject: %s" b8d720
Hash: b8d720f8340221f2146e4e4870bf2ee0bc48f2d5
Parents: 56cd7859e05c36c06b56d013b55a252d0bb7e158 9ea88f22fc6269854151c571162c5bcf958bee2b
Subject: Merge pull request #23916 from hashicorp/cgriggs01-stable
```

Также подтверждается через `git cat-file -p b8d720` (две строки `parent`).

## 4. Коммиты между тегами `v0.12.23` и `v0.12.24`

Диапазон `v0.12.23..v0.12.24` содержит 10 коммитов (включая релизный коммит самого тега `v0.12.24`; строго между двумя тегами – 9 коммитов):

| # | Полный хеш | Комментарий |
|---|---|---|
| 1 | `33ff1c03bb960b332be3af2e333462dde88b279e` | `v0.12.24` *(коммит самого тега `v0.12.24`)* |
| 2 | `b14b74c4939dcab573326f4e3ee2a62e23e12f89` | `[Website] vmc provider links` |
| 3 | `3f235065b9347a758efadc92295b540ee0a5e26e` | `Update CHANGELOG.md` |
| 4 | `6ae64e247b332925b872447e9ce869657281c2bf` | `registry: Fix panic when server is unreachable` |
| 5 | `5c619ca1baf2e21a155fcdb4c264cc9e24a2a353` | `website: Remove links to the getting started guide's old location` |
| 6 | `06275647e2b53d97d4f0a19a0fec11f6d69820b5` | `Update CHANGELOG.md` |
| 7 | `d5f9411f5108260320064349b757f55c09bc4b80` | `command: Fix bug when using terraform login on Windows` |
| 8 | `4b6d06cc5dcb78af637bbb19c198faff37a066ed` | `Update CHANGELOG.md` |
| 9 | `dd01a35078f040ca984cdd349f18d0b67e486c35` | `Update CHANGELOG.md` |
| 10 | `225466bc3e5f35baa5d07197bbc079345b77525e` | `Cleanup after v0.12.23 release` |

Как получено:

```text
$ git log --oneline --no-abbrev-commit v0.12.23..v0.12.24
33ff1c03bb960b332be3af2e333462dde88b279e v0.12.24
b14b74c4939dcab573326f4e3ee2a62e23e12f89 [Website] vmc provider links
3f235065b9347a758efadc92295b540ee0a5e26e Update CHANGELOG.md
6ae64e247b332925b872447e9ce869657281c2bf registry: Fix panic when server is unreachable
5c619ca1baf2e21a155fcdb4c264cc9e24a2a353 website: Remove links to the getting started guide's old location
06275647e2b53d97d4f0a19a0fec11f6d69820b5 Update CHANGELOG.md
d5f9411f5108260320064349b757f55c09bc4b80 command: Fix bug when using terraform login on Windows
4b6d06cc5dcb78af637bbb19c198faff37a066ed Update CHANGELOG.md
dd01a35078f040ca984cdd349f18d0b67e486c35 Update CHANGELOG.md
225466bc3e5f35baa5d07197bbc079345b77525e Cleanup after v0.12.23 release
```

## 5. Коммит создания функции `func providerSource(...)`

- **Коммит:** `8c928e83589d90a031f811fae52a81be7153e82f`
- **Комментарий:** `main: Consult local directories as potential mirrors of providers`
- **Файл:** `provider_source.go`
- **Автор и дата:** Martin Atkins, Thu Apr 2 18:04:39 2020 -0700

Как получено: сначала проверил текущее расположение через `git grep -n "func providerSource"` (`provider_source.go:26`), затем проследил историю создания и изменений функции через `-S` и `-L`:

```text
$ git log -S "func providerSource(" --oneline --no-abbrev-commit --stat
8c928e83589d90a031f811fae52a81be7153e82f main: Consult local directories as potential mirrors of providers
 provider_source.go | 89 ++++++++++++++++++++++++++++++++++++++++++++++++++++++
 1 file changed, 89 insertions(+)

$ git log -L :providerSource:provider_source.go --no-patch --format="%H | %ad | %an | %s"
5af1e6234ab6da412fb8637393c5a17a1b293663 | Tue Apr 21 16:28:59 2020 -0700 | Martin Atkins | main: Honor explicit provider_installation CLI config when present
92d6a30bb4e8fbad0968a9915c6d90435a4a08f6 | Wed Apr 15 11:48:24 2020 -0700 | Martin Atkins | main: skip direct provider installation for providers available locally
8c928e83589d90a031f811fae52a81be7153e82f | Thu Apr 2 18:04:39 2020 -0700 | Martin Atkins | main: Consult local directories as potential mirrors of providers
```

## 6. Все коммиты, в которых была изменена функция `globalPluginDirs`

В актуальной истории репозитория файл `plugins.go` был перенесен в `internal/command/cliconfig/plugins.go`, а сама функция экспортирована как `GlobalPluginDirs` (коммит `7c4aeac5`, ноябрь 2024). Всего история тела функции включает **6 коммитов** (от создания до переименования):

| # | Полный хеш | Дата | Автор | Комментарий |
|---|---|---|---|---|
| 1 | `8364383c359a6b738a436d1b7745ccdce178df47` | 2017-04-13 | Martin Atkins | `Push plugin discovery down into command package` *(создание в `plugins.go`)* |
| 2 | `66ebff90cdfaa6938f26f908c7ebad8d547fea17` | 2017-05-03 | James Bardin | `move some more plugin search path logic to command` |
| 3 | `41ab0aef7a0fe030e84018973a64135b11abcd70` | 2017-08-09 | James Bardin | `Add missing OS_ARCH dir to global plugin paths` |
| 4 | `52dbf94834cb970b510f2fba853a5b49ad9b1a46` | 2017-08-09 | James Bardin | `keep .terraform.d/plugins for discovery` |
| 5 | `78b12205587fe839f10d946ea3fdc06719decb05` | 2020-01-13 | Pam Selle | `Remove config.go and update things using its aliases` |
| 6 | `7c4aeac5f30aed09c5ef3198141b033eea9912be` | 2024-11-05 | Liam Cervante | `stacks: load credentials from config file on startup (#35952)` *(перенос `plugins.go` → `internal/command/cliconfig/plugins.go` и переименование `globalPluginDirs` → `GlobalPluginDirs`)* |

Как получено: поскольку `plugins.go` в `HEAD` отсутствует, сначала нашел коммиты с определением через `git log -S "func globalPluginDirs" --stat` (увидел перенос в `internal/command/cliconfig/plugins.go`), а затем проследил всю историю тела функции с помощью `git log -L`:

```text
$ git log -L :GlobalPluginDirs:internal/command/cliconfig/plugins.go --no-patch --format="%H | %ad | %an | %s"
7c4aeac5f30aed09c5ef3198141b033eea9912be | Tue Nov 5 16:13:08 2024 +0100 | Liam Cervante | stacks: load credentials from config file on startup (#35952)
78b12205587fe839f10d946ea3fdc06719decb05 | Mon Jan 13 16:50:05 2020 -0500 | Pam Selle | Remove config.go and update things using its aliases
52dbf94834cb970b510f2fba853a5b49ad9b1a46 | Wed Aug 9 17:46:49 2017 -0400 | James Bardin | keep .terraform.d/plugins for discovery
41ab0aef7a0fe030e84018973a64135b11abcd70 | Wed Aug 9 10:34:11 2017 -0400 | James Bardin | Add missing OS_ARCH dir to global plugin paths
66ebff90cdfaa6938f26f908c7ebad8d547fea17 | Wed May 3 22:24:51 2017 -0400 | James Bardin | move some more plugin search path logic to command
8364383c359a6b738a436d1b7745ccdce178df47 | Thu Apr 13 18:05:58 2017 -0700 | Martin Atkins | Push plugin discovery down into command package
```

## 7. Автор функции `synchronizedWriters`

- **Автор:** **Martin Atkins** (`mart@degeneration.co.uk`)
- **Коммит создания:** `5ac311e2a91e381e2f52234668b49ba670aa0fe5` (`main: synchronize writes to VT100-faker on Windows`, 3 мая 2017, файл `synchronized_writers.go`)
- *Примечание:* в актуальном `HEAD` файл уже удален в коммите `bdfea50cc85161dea41be0fe3381fd98731ff786` (`remove unused`, James Bardin, 30 ноября 2020), поэтому поиск велся по истории коммитов.

Как получено:

```text
$ git log -S "synchronizedWriters" --format="%H | %an <%ae> | %ad | %s" --stat
bdfea50cc85161dea41be0fe3381fd98731ff786 | James Bardin <j.bardin@gmail.com> | Mon Nov 30 18:02:04 2020 -0500 | remove unused
 synchronized_writers.go | 31 -------------------------------
fd4f7eb0b935e5a838810564fd549afe710ae19a | James Bardin <j.bardin@gmail.com> | Wed Oct 21 13:06:23 2020 -0400 | remove prefixed io
 main.go | 98 ++++-------------------------------------------------------------
5ac311e2a91e381e2f52234668b49ba670aa0fe5 | Martin Atkins <mart@degeneration.co.uk> | Wed May 3 16:25:41 2017 -0700 | main: synchronize writes to VT100-faker on Windows
 main.go                 |  9 +++++++++
 synchronized_writers.go | 31 +++++++++++++++++++++++++++++++
```
