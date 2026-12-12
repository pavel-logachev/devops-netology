# devops-netology
Домашние работы курса Нетологии DevOps-инженер: модуль Git

Репозиторий для домашних заданий курса Нетологии «DevOps-инженер с нуля».

## Что игнорирует terraform/.gitignore

Файл `terraform/.gitignore` взят из шаблона github/gitignore для Terraform. Благодаря ему в репозиторий не попадут:

- каталоги `.terraform/` в любом месте – туда Terraform скачивает провайдеры и модули, их всегда можно загрузить заново;
- файлы `*.tfstate` и любые файлы с `.tfstate.` в имени, например `terraform.tfstate.backup` – в состоянии хранятся реальные адреса, идентификаторы и иногда пароли;
- журналы падений `crash.log` и `crash.*.log`;
- файлы переменных `*.tfvars` и `*.tfvars.json` – в них обычно лежат токены и другие секреты;
- файлы переопределений `override.tf`, `override.tf.json`, `*_override.tf`, `*_override.tf.json` – они нужны только на конкретной машине;
- сохраненные планы `*tfplan*`;
- конфигурация CLI `.terraformrc` и `terraform.rc`.

Строки шаблона с `!` и примером `example_override.tf` закомментированы, поэтому исключений из этих правил нет. Корневой `.gitignore` дополнительно отсекает служебные файлы редакторов и ОС: `.idea/`, `.vscode/`, `.DS_Store`, `Thumbs.db`.
Fix branch: строка добавлена в ветке fix от коммита Prepare to delete and move.
