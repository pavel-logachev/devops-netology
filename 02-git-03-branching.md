# Домашнее задание «Ветвления в Git»

Условие: [02-git-03-branching](https://github.com/netology-code/sysadm-homeworks/blob/devsys10/02-git-03-branching/README.md).

График Network в репозитории: https://github.com/pavel-logachev/devops-netology/network

## Что сделано по шагам

### 1. Подготовка `branching/merge.sh` и `branching/rebase.sh`

В корне репозитория `devops-netology` на ветке `main` создан каталог `branching` с двумя одинаковыми скриптами `merge.sh` и `rebase.sh` (вывод всех параметров через `"$*"`), зафиксирован коммит `prepare for merge and rebase` (`3b60db8`) и отправлен в `origin/main`.

### 2. Ветка `git-merge` (`branching/merge.sh`)

От коммита `3b60db8` создана ветка `git-merge` и сделаны два коммита с отправкой в `origin`:

- `63dd288` – `merge: @ instead *` (замена `"$*"` на `"$@"`);
- `eea560a` – `merge: use shift` (цикл `while [[ -n "$1" ]]` со сдвигом `shift`).

### 3. Параллельное изменение в `main`

После возврата в `main` изменен файл `branching/rebase.sh` (перебор `"$@"` и строка `echo "====="`), создан коммит `ba50e08` (`main: update rebase.sh`) и отправлен в `origin/main`.

### 4. Ветка `git-rebase` (`branching/rebase.sh`)

Выполнен переход на коммит `3b60db8` (`prepare for merge and rebase`), создана ветка `git-rebase`, в ней изменен `branching/rebase.sh` двумя коммитами с отправкой в `origin`:

- `46738fc` – `git-rebase 1` (`echo "Parameter: $param"` и `echo "====="`);
- `bd14a19` – `git-rebase 2` (замена строки на `echo "Next parameter: $param"`).

Промежуточное состояние веток в GitHub Network до слияния:

![Созданы обе ветки git-merge и git-rebase](img/branching-01-branches.png)

### 5. Merge ветки `git-merge` в `main`

Слияние `git-merge` в `main` прошло без конфликтов, потому что ветки меняли разные файлы (`merge.sh` и `rebase.sh`):

```text
$ git checkout main
$ git merge git-merge --no-edit
Merge made by the 'ort' strategy.
 branching/merge.sh | 5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)

$ git push origin main
To https://github.com/pavel-logachev/devops-netology.git
   ba50e08..1d1256e  main -> main
```

Создан merge-коммит `1d1256e` (`Merge branch 'git-merge'`).

### 6. Интерактивный Rebase ветки `git-rebase` на `main`

На ветке `git-rebase` запущен `git rebase -i main`, второй коммит (`bd14a19`) отмечен как `fixup`.

1. **Первый конфликт** на коммите `46738fc` (`git-rebase 1`) в `branching/rebase.sh`:
   ```bash
   <<<<<<< HEAD
       echo "\$@ Parameter #$count = $param"
   =======
       echo "Parameter: $param"
   >>>>>>> 46738fc (git-rebase 1)
   ```
   По условию оставлен вариант из `HEAD` (`echo "\$@ Parameter #$count = $param"`). Поскольку после такого разрешения файл полностью совпал с `main`, в современных версиях Git первый коммит становится пустым и при обычном `--continue` отбрасывается (из-за чего следующий `fixup` попытался бы изменить `Merge branch 'git-merge'`). Чтобы `fixup` объединился именно с `git-rebase 1` поверх `1d1256e`, первый коммит зафиксирован через `git commit --allow-empty -m "git-rebase 1"`, затем выполнен `git rebase --continue`.

2. **Второй конфликт** на коммите `bd14a19` (`git-rebase 2`):
   ```bash
   <<<<<<< HEAD
       echo "\$@ Parameter #$count = $param"
   =======
       echo "Next parameter: $param"
   >>>>>>> bd14a19 (git-rebase 2)
   ```
   Оставлена строка `echo "Next parameter: $param"`, затем `git add branching/rebase.sh` и `git rebase --continue`. Два коммита объединены в один коммит `b09bafe` (`git-rebase 1`) поверх `1d1256e`.

3. **Отправка переписанной истории:**
   Обычный push ожидаемо отклонен, потому что перебазирование изменило хеш и родителя коммита ветки `git-rebase`:
   ```text
   $ git push -u origin git-rebase
   To https://github.com/pavel-logachev/devops-netology.git
    ! [rejected]        git-rebase -> git-rebase (non-fast-forward)
   ```
   После этого выполнен `force`-push:
   ```text
   $ git push -u origin git-rebase -f
   To https://github.com/pavel-logachev/devops-netology.git
    + bd14a19...b09bafe git-rebase -> git-rebase (forced update)
   ```

4. **Fast-forward слияние `git-rebase` в `main`:**
   ```text
   $ git checkout main
   $ git merge git-rebase
   Updating 1d1256e..b09bafe
   Fast-forward
    branching/rebase.sh | 2 +-
    1 file changed, 1 insertion(+), 1 deletion(-)

   $ git push origin main
   To https://github.com/pavel-logachev/devops-netology.git
      1d1256e..b09bafe  main -> main
   ```

## Итоговый граф и файлы

```text
$ git log --all --graph --oneline --decorate -n 15
* b09bafe (HEAD -> main, origin/main, origin/git-rebase, origin/HEAD, git-rebase) git-rebase 1
*   1d1256e Merge branch 'git-merge'
|\
| * eea560a (origin/git-merge, git-merge) merge: use shift
| * 63dd288 merge: @ instead *
* | ba50e08 main: update rebase.sh
|/
* 3b60db8 prepare for merge and rebase
* 2735032 (gitlab/main) Add homework 02-git-02-base report
* f895009 (tag: v0.1, tag: v0.0) Add homework 02-git-01-vcs report
* b39f35e Moved and deleted
| * 8eaae9d (origin/fix, gitlab/fix, fix) Update README in fix branch
|/
* 0bbf79b Prepare to delete and move
* 85a2ff6 Added gitignore
* bf6689d First commit
* 77fc734 Initial commit
```

Итоговый граф веток после merge и fast-forward rebase (зеркало GitLab; идентичная история в GitHub Network: https://github.com/pavel-logachev/devops-netology/network):

![Итоговый граф веток после merge и rebase](img/branching-03-final.png)

Итоговое содержимое скриптов:
- [branching/merge.sh](branching/merge.sh) – перебор параметров через `while [[ -n "$1" ]]` и `shift`;
- [branching/rebase.sh](branching/rebase.sh) – перебор `"$@"` с выводом `echo "Next parameter: $param"` и `echo "====="`.
