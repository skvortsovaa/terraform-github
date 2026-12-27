# Terraform GitHub Lab

Infrastructure-as-code exercise demonstrating declarative management of GitHub repository resources using Terraform.

**Stack:** Terraform · GitHub provider · HCL

- Public repository provisioning.
- Main branch protection with required review.
- Collaborator configuration and an initially disabled webhook.
- Terraform variables, lock file and sample configuration.

## Safety and scope

This is a lab configuration. **Do not run `terraform apply` against your account without reviewing the plan:** it creates resources and changes access settings. Do not commit credentials, state, saved plans or real variable values.

## Подробная документация (RU)

Практическая работа № 13. Инфраструктура как код.

Проект предназначен для управления ресурсами GitHub
с помощью Terraform.

## Управляемые ресурсы

- Публичный репозиторий devops-terraform-lab.
- Правило защиты ветки main.
- Коллаборатор с правом записи.
- Webhook для событий issues и pull_request.

## Запуск

Требуется Terraform версии 1.6 или новее.

Скопируйте пример файла переменных:

    cp terraform.tfvars.example terraform.tfvars

Замените заглушки актуальными значениями.

Создайте персональный токен GitHub (classic)
с разрешением public_repo и установите переменную окружения:

    read -r -s -p 'GitHub token: ' GITHUB_TOKEN
    printf '\n'
    export GITHUB_TOKEN

Инициализируйте проект:

    terraform init
    terraform fmt
    terraform validate

Сформируйте и проверьте план:

    terraform plan -out=lab.tfplan
    terraform show lab.tfplan

Примените проверенный план:

    terraform apply lab.tfplan

Для создания новой инфраструктуры имя репозитория
должно быть свободно.

Для управления существующими ресурсами необходим
исходный state или импорт ресурсов.

Клонирование Git-репозитория не восстанавливает state Terraform.

Токен, state, сохранённые планы и реальные значения
переменных не должны попадать в Git.

После завершения работы:

    unset GITHUB_TOKEN
