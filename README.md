# devops-netology

Домашние работы курса Нетологии DevOps-инженер: модуль Git

Репозиторий для домашних заданий курса Нетологии «DevOps-инженер с нуля».

## Домашнее задание «Системы контроля версий»

Условие: [02-git-01-vcs](https://github.com/netology-code/sysadm-homeworks/blob/devsys10/02-git-01-vcs/README.md).

Создал на GitHub публичный репозиторий `devops-netology` с галочкой «Initialize this repository with a README», склонировал его по HTTPS и прошел все шаги условия. Для HTTPS-доступа использую токен GitHub CLI (`gh auth login`), Git берет его через credential helper `gh auth git-credential`, поэтому пароль при `git push` не запрашивается. Имя и email задал командой `git config --global`.

Что сделал по шагам:

1. После клонирования `git status` показал чистое дерево. Дописал строку в `README.md` – файл перешел в состояние `modified`.
2. `git diff` показывал правку, пока файл не был добавлен в индекс, а `git diff --staged` был пуст. После `git add README.md` стало наоборот: `git diff` пуст, правка видна в `git diff --staged`. После коммита `First commit` обе команды пусты, `git status` сообщает, что ветка опережает `origin/main` на один коммит.
3. Создал корневой `.gitignore` (сразу после создания он был `untracked`), добавил его в индекс. Создал каталог `terraform` с `.gitignore` из шаблона [Terraform.gitignore](https://github.com/github/gitignore/blob/main/Terraform.gitignore), описал правила ниже и закоммитил все с сообщением `Added gitignore`.
4. Создал `will_be_deleted.txt` и `will_be_moved.txt`, закоммитил их как `Prepare to delete and move`. Затем `git rm will_be_deleted.txt` и `git mv will_be_moved.txt has_been_moved.txt`, `git status` показал `deleted` и `renamed`, коммит `Moved and deleted`.
5. Проверил историю через `git log` и отправил коммиты командой `git push`.

### Что будет игнорироваться благодаря terraform/.gitignore

- каталоги `.terraform/` – туда Terraform скачивает провайдеры и модули, их всегда можно загрузить заново;
- файлы состояния `*.tfstate` и их копии вида `*.tfstate.*`, например `terraform.tfstate.backup` – в состоянии хранятся реальные адреса, идентификаторы ресурсов и иногда пароли;
- файл блокировки `.terraform.tfstate.lock.info`, который появляется на время `terraform apply`;
- журналы падений `crash.log` и `crash.*.log`;
- файлы значений переменных `*.tfvars` и `*.tfvars.json` – в них обычно лежат токены и другие секреты;
- файлы переопределений `override.tf`, `override.tf.json`, `*_override.tf`, `*_override.tf.json` – они меняют ресурсы только на конкретной машине;
- файлы настроек CLI `.terraformrc` и `terraform.rc`.

Строки шаблона для `*tfplan*`, `*.dot`, `planout` и исключение `!example_override.tf` закомментированы, поэтому сохраненные планы и графы пока не игнорируются. Корневой `.gitignore` дополнительно отсекает служебные файлы редакторов и ОС: `.idea/`, `.vscode/`, `.DS_Store`, `Thumbs.db`.

### Проверка

```
$ git log --oneline
b39f35e Moved and deleted
0bbf79b Prepare to delete and move
85a2ff6 Added gitignore
bf6689d First commit
77fc734 Initial commit
```

Коммиты на GitHub:

![Коммиты в репозитории](img/commits.png)

Содержимое репозитория после push:

![Репозиторий на GitHub](img/repo.png)

### Журнал команд

<details>
<summary>Первый коммит: git status, git diff, git diff --staged</summary>

```
$ git clone https://github.com/pavel-logachev/devops-netology.git
Cloning into 'devops-netology'...

$ git config --global user.name 'Pavel Logachev'

$ git config --global user.email 284014487+pavel-logachev@users.noreply.github.com

$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

$ git status
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

no changes added to commit (use "git add" and/or "git commit -a")

$ git diff
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
diff --git a/README.md b/README.md
index 0ebd7b5..f56167c 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,4 @@
 # devops-netology
 Домашние работы курса Нетологии DevOps-инженер: модуль Git
+
+Репозиторий для домашних заданий курса Нетологии «DevOps-инженер с нуля».

$ git diff --staged

$ git add README.md
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it

$ git diff

$ git diff --staged
diff --git a/README.md b/README.md
index 0ebd7b5..f56167c 100644
--- a/README.md
+++ b/README.md
@@ -1,2 +1,4 @@
 # devops-netology
 Домашние работы курса Нетологии DevOps-инженер: модуль Git
+
+Репозиторий для домашних заданий курса Нетологии «DevOps-инженер с нуля».

$ git commit -m 'First commit'
[main bf6689d] First commit
 1 file changed, 2 insertions(+)

$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean

$ git diff

$ git diff --staged
```

</details>

<details>
<summary>.gitignore, удаление и перемещение файлов</summary>

```
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore

nothing added to commit but untracked files present (use "git add" to track)

$ git add .gitignore
warning: in the working copy of '.gitignore', LF will be replaced by CRLF the next time Git touches it

$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   .gitignore


$ cat terraform/.gitignore
# Local .terraform directories
.terraform/

# .tfstate files
*.tfstate
*.tfstate.*

# Crash log files
crash.log
crash.*.log

# Exclude all .tfvars files, which are likely to contain sensitive data, such as
# password, private keys, and other secrets. These should not be part of version
# control as they are data points which are potentially sensitive and subject
# to change depending on the environment.
*.tfvars
*.tfvars.json

# Ignore override files as they are usually used to override resources locally and so
# are not checked in
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Ignore transient lock info files created by terraform apply
.terraform.tfstate.lock.info

# Include override files you do wish to add to version control using negated pattern
# !example_override.tf

# Include tfplan files to ignore the plan output of command: terraform plan -out=tfplan
# example: *tfplan*

# Ignore CLI configuration files
.terraformrc
terraform.rc

# Optional: ignore graph output files generated by `terraform graph`
# *.dot

# Optional: ignore plan files saved before destroying Terraform configuration
# Uncomment the line below if you want to ignore planout files.
# planout

$ git add .
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'terraform/.gitignore', LF will be replaced by CRLF the next time Git touches it

$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	new file:   .gitignore
	modified:   README.md
	new file:   terraform/.gitignore


$ git commit -m 'Added gitignore'
[main 85a2ff6] Added gitignore
 3 files changed, 63 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 terraform/.gitignore

$ git add will_be_deleted.txt will_be_moved.txt
warning: in the working copy of 'will_be_deleted.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'will_be_moved.txt', LF will be replaced by CRLF the next time Git touches it

$ git commit -m 'Prepare to delete and move'
[main 0bbf79b] Prepare to delete and move
 2 files changed, 2 insertions(+)
 create mode 100644 will_be_deleted.txt
 create mode 100644 will_be_moved.txt

$ git rm will_be_deleted.txt
rm 'will_be_deleted.txt'

$ git mv will_be_moved.txt has_been_moved.txt

$ git status
On branch main
Your branch is ahead of 'origin/main' by 3 commits.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	renamed:    will_be_moved.txt -> has_been_moved.txt
	deleted:    will_be_deleted.txt


$ git commit -m 'Moved and deleted'
[main b39f35e] Moved and deleted
 2 files changed, 1 deletion(-)
 rename will_be_moved.txt => has_been_moved.txt (100%)
 delete mode 100644 will_be_deleted.txt

$ git log --oneline
b39f35e Moved and deleted
0bbf79b Prepare to delete and move
85a2ff6 Added gitignore
bf6689d First commit
77fc734 Initial commit

$ ls -A
.git
.gitignore
has_been_moved.txt
README.md
terraform
```

</details>

<details>
<summary>git push и итоговый git log</summary>

```
$ git push origin main
To https://github.com/pavel-logachev/devops-netology.git
   77fc734..b39f35e  main -> main

$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

$ git log
commit b39f35e30206d2a2755a1b6bd5bcb572db9d9e54
Author: Pavel Logachev <284014487+pavel-logachev@users.noreply.github.com>
Date:   Thu Dec 10 10:03:09 2026 +0300

    Moved and deleted

commit 0bbf79b3d3227136d282c13bfe0f73e221274d81
Author: Pavel Logachev <284014487+pavel-logachev@users.noreply.github.com>
Date:   Thu Dec 10 10:03:09 2026 +0300

    Prepare to delete and move

commit 85a2ff67d99c6b780cdc541812b1ac11ac82400e
Author: Pavel Logachev <284014487+pavel-logachev@users.noreply.github.com>
Date:   Thu Dec 10 10:03:09 2026 +0300

    Added gitignore

commit bf6689da930891f4082b47f5f47a45f5e5a2e622
Author: Pavel Logachev <284014487+pavel-logachev@users.noreply.github.com>
Date:   Thu Dec 10 10:02:47 2026 +0300

    First commit

commit 77fc734f25a3859f1b6f4937518493b727d5299d
Author: Pavel Logachev <github@logachev.net>
Date:   Thu Dec 10 10:02:21 2026 +0300

    Initial commit
```

</details>
