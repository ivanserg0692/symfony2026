# Symfony

[English](README.md) | **Русский**

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [О проекте](#%D0%BE-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B5)
  - [Результаты нагрузочных тестов](#%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D1%8B-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D1%87%D0%BD%D1%8B%D1%85-%D1%82%D0%B5%D1%81%D1%82%D0%BE%D0%B2)
  - [Обзор](#%D0%BE%D0%B1%D0%B7%D0%BE%D1%80)
  - [Возможности проекта](#%D0%B2%D0%BE%D0%B7%D0%BC%D0%BE%D0%B6%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)
  - [Текущий статус](#%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B8%D0%B9-%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81)
  - [Frontend-приложение](#frontend-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5)
  - [Скриншоты frontend](#%D1%81%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82%D1%8B-frontend)
    - [Витрина магазина](#%D0%B2%D0%B8%D1%82%D1%80%D0%B8%D0%BD%D0%B0-%D0%BC%D0%B0%D0%B3%D0%B0%D0%B7%D0%B8%D0%BD%D0%B0)
  - [Об авторе](#%D0%BE%D0%B1-%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B5)
- [Архитектура и технологический стек](#%D0%B0%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%B8-%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9-%D1%81%D1%82%D0%B5%D0%BA)
  - [Архитектура сервисов](#%D0%B0%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2)
    - [API Gateway](#api-gateway)
  - [Области приложения](#%D0%BE%D0%B1%D0%BB%D0%B0%D1%81%D1%82%D0%B8-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F)
  - [Каталог исходников](#%D0%BA%D0%B0%D1%82%D0%B0%D0%BB%D0%BE%D0%B3-%D0%B8%D1%81%D1%85%D0%BE%D0%B4%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2)
  - [Структура проекта](#%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0)
  - [Технологический стек и назначение компонентов](#%D1%82%D0%B5%D1%85%D0%BD%D0%BE%D0%BB%D0%BE%D0%B3%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B9-%D1%81%D1%82%D0%B5%D0%BA-%D0%B8-%D0%BD%D0%B0%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%BE%D0%B2)
- [Запуск и настройка](#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0)
  - [Внешние зависимости](#%D0%B2%D0%BD%D0%B5%D1%88%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B2%D0%B8%D1%81%D0%B8%D0%BC%D0%BE%D1%81%D1%82%D0%B8)
  - [Запуск через Docker Compose](#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-docker-compose)
    - [Профили окружения](#%D0%BF%D1%80%D0%BE%D1%84%D0%B8%D0%BB%D0%B8-%D0%BE%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F)
  - [Multi-stage сборка PHP image](#multi-stage-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0-php-image)
  - [Включенные инструменты](#%D0%B2%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D1%8B)
  - [Git-идентичность](#git-%D0%B8%D0%B4%D0%B5%D0%BD%D1%82%D0%B8%D1%87%D0%BD%D0%BE%D1%81%D1%82%D1%8C)
  - [Настройка Doctrine и базы данных](#%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-doctrine-%D0%B8-%D0%B1%D0%B0%D0%B7%D1%8B-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
  - [Запуск через Kubernetes](#%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-kubernetes)
- [Прикладные сценарии](#%D0%BF%D1%80%D0%B8%D0%BA%D0%BB%D0%B0%D0%B4%D0%BD%D1%8B%D0%B5-%D1%81%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8)
  - [Модерация в админке и уведомления](#%D0%BC%D0%BE%D0%B4%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B2-%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD%D0%BA%D0%B5-%D0%B8-%D1%83%D0%B2%D0%B5%D0%B4%D0%BE%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F)
  - [Экспорт новостей и batch-обработка](#%D1%8D%D0%BA%D1%81%D0%BF%D0%BE%D1%80%D1%82-%D0%BD%D0%BE%D0%B2%D0%BE%D1%81%D1%82%D0%B5%D0%B9-%D0%B8-batch-%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0)
  - [Домен интернет-магазина](#%D0%B4%D0%BE%D0%BC%D0%B5%D0%BD-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82-%D0%BC%D0%B0%D0%B3%D0%B0%D0%B7%D0%B8%D0%BD%D0%B0)
  - [gRPC-контракты и сервисные сценарии](#grpc-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D1%8B-%D0%B8-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BD%D1%8B%D0%B5-%D1%81%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8)
  - [Индексация каталога в Elasticsearch](#%D0%B8%D0%BD%D0%B4%D0%B5%D0%BA%D1%81%D0%B0%D1%86%D0%B8%D1%8F-%D0%BA%D0%B0%D1%82%D0%B0%D0%BB%D0%BE%D0%B3%D0%B0-%D0%B2-elasticsearch)
- [API и аутентификация](#api-%D0%B8-%D0%B0%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F)
  - [API Documentation](#api-documentation)
  - [JWT Authentication](#jwt-authentication)
  - [API Endpoints](#api-endpoints)
    - [API Gateway Public API](#api-gateway-public-api)
    - [Symfony API](#symfony-api)
    - [Catalog Service API](#catalog-service-api)
    - [Cart Service API](#cart-service-api)
- [Мониторинг и производительность](#%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-%D0%B8-%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D1%8C)
  - [Мониторинг и нагрузочное тестирование](#%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-%D0%B8-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5)
    - [Текущий performance baseline](#%D1%82%D0%B5%D0%BA%D1%83%D1%89%D0%B8%D0%B9-performance-baseline)
    - [Elasticsearch: реализация и измеренные результаты](#elasticsearch-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D0%B8%D0%B7%D0%BC%D0%B5%D1%80%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82%D1%8B)
    - [Результат производительности Task 9](#%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82-%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8-task-9)
  - [Мониторинг Kubernetes](#%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-kubernetes)
    - [Производительность и ресурсы Kubernetes](#%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D1%8C-%D0%B8-%D1%80%D0%B5%D1%81%D1%83%D1%80%D1%81%D1%8B-kubernetes)
- [Ход разработки](#%D1%85%D0%BE%D0%B4-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B8)
  - [Задачи](#%D0%B7%D0%B0%D0%B4%D0%B0%D1%87%D0%B8)
    - [`Task 1`: Запуск Swagger-документации и подготовка базового News API - done](#task-1-%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA-swagger-%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%86%D0%B8%D0%B8-%D0%B8-%D0%BF%D0%BE%D0%B4%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B1%D0%B0%D0%B7%D0%BE%D0%B2%D0%BE%D0%B3%D0%BE-news-api---done)
    - [`Task 2`: Добавление JWT-аутентификации и ручек авторизации - done](#task-2-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-jwt-%D0%B0%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D0%B8-%D0%B8-%D1%80%D1%83%D1%87%D0%B5%D0%BA-%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D0%B8---done)
    - [`Task 3`: Добавление проверки доступа к News API - done](#task-3-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%BA%D0%B8-%D0%B4%D0%BE%D1%81%D1%82%D1%83%D0%BF%D0%B0-%D0%BA-news-api---done)
    - [`Task 4`: Добавление уведомлений через email и внутренние notifications - done](#task-4-%D0%B4%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D1%83%D0%B2%D0%B5%D0%B4%D0%BE%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D0%B9-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-email-%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%B5-notifications---done)
    - [`Task 5`: Экспорт новостей в S3 через очередь - done](#task-5-%D1%8D%D0%BA%D1%81%D0%BF%D0%BE%D1%80%D1%82-%D0%BD%D0%BE%D0%B2%D0%BE%D1%81%D1%82%D0%B5%D0%B9-%D0%B2-s3-%D1%87%D0%B5%D1%80%D0%B5%D0%B7-%D0%BE%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D1%8C---done)
    - [`Task 6`: Frontend-приложение на refine для существующего API - done](#task-6-frontend-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BD%D0%B0-refine-%D0%B4%D0%BB%D1%8F-%D1%81%D1%83%D1%89%D0%B5%D1%81%D1%82%D0%B2%D1%83%D1%8E%D1%89%D0%B5%D0%B3%D0%BE-api---done)
    - [`Task 7`: Архитектура backend-сервисов с nginx API Gateway, основным Symfony-сервисом и внутренним gRPC - completed](#task-7-%D0%B0%D1%80%D1%85%D0%B8%D1%82%D0%B5%D0%BA%D1%82%D1%83%D1%80%D0%B0-backend-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2-%D1%81-nginx-api-gateway-%D0%BE%D1%81%D0%BD%D0%BE%D0%B2%D0%BD%D1%8B%D0%BC-symfony-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%BC-%D0%B8-%D0%B2%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%BC-grpc---completed)
      - [`Task 7.1`: Разработка backend-сервисов Catalog Service и Order/Cart Service - completed](#task-71-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-backend-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2-catalog-service-%D0%B8-ordercart-service---completed)
      - [`Task 7.2`: Доработка Cart/Order endpoints, которым нужны gRPC-интеграции - completed](#task-72-%D0%B4%D0%BE%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-cartorder-endpoints-%D0%BA%D0%BE%D1%82%D0%BE%D1%80%D1%8B%D0%BC-%D0%BD%D1%83%D0%B6%D0%BD%D1%8B-grpc-%D0%B8%D0%BD%D1%82%D0%B5%D0%B3%D1%80%D0%B0%D1%86%D0%B8%D0%B8---completed)
      - [`Task 7.3`: Реализация внешнего API Gateway для публичного REST/HTTP контракта - completed](#task-73-%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%B2%D0%BD%D0%B5%D1%88%D0%BD%D0%B5%D0%B3%D0%BE-api-gateway-%D0%B4%D0%BB%D1%8F-%D0%BF%D1%83%D0%B1%D0%BB%D0%B8%D1%87%D0%BD%D0%BE%D0%B3%D0%BE-resthttp-%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%B0---completed)
    - [`Task 8`: Мониторинг и нагрузочное тестирование интернет-магазина - completed](#task-8-%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-%D0%B8-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82-%D0%BC%D0%B0%D0%B3%D0%B0%D0%B7%D0%B8%D0%BD%D0%B0---completed)
    - [`Task 9`: Оптимизация производительности приложения, повышение RPS и настройка PHP-окружения - completed](#task-9-%D0%BE%D0%BF%D1%82%D0%B8%D0%BC%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BF%D0%BE%D0%B2%D1%8B%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-rps-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-php-%D0%BE%D0%BA%D1%80%D1%83%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F---completed)
    - [`Task 10`: Elasticsearch read-модель каталога для поиска, фильтрации, агрегаций и пресетов - done](#task-10-elasticsearch-read-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C-%D0%BA%D0%B0%D1%82%D0%B0%D0%BB%D0%BE%D0%B3%D0%B0-%D0%B4%D0%BB%D1%8F-%D0%BF%D0%BE%D0%B8%D1%81%D0%BA%D0%B0-%D1%84%D0%B8%D0%BB%D1%8C%D1%82%D1%80%D0%B0%D1%86%D0%B8%D0%B8-%D0%B0%D0%B3%D1%80%D0%B5%D0%B3%D0%B0%D1%86%D0%B8%D0%B9-%D0%B8-%D0%BF%D1%80%D0%B5%D1%81%D0%B5%D1%82%D0%BE%D0%B2---done)
    - [`Task 11`: Нагрузочное тестирование и мониторинг Kubernetes — документирование завершено](#task-11-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B8-%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-kubernetes--%D0%B4%D0%BE%D0%BA%D1%83%D0%BC%D0%B5%D0%BD%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%B2%D0%B5%D1%80%D1%88%D0%B5%D0%BD%D0%BE)
    - [`Task 12`: Разработка фронтенда интернет-магазина - done](#task-12-%D1%80%D0%B0%D0%B7%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-%D1%84%D1%80%D0%BE%D0%BD%D1%82%D0%B5%D0%BD%D0%B4%D0%B0-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82-%D0%BC%D0%B0%D0%B3%D0%B0%D0%B7%D0%B8%D0%BD%D0%B0---done)
  - [История изменений](#%D0%B8%D1%81%D1%82%D0%BE%D1%80%D0%B8%D1%8F-%D0%B8%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B9)
    - [2026-04-16](#2026-04-16)
    - [2026-04-10](#2026-04-10)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## О проекте

Платформа объединяет систему публикации новостей и интернет-магазин. Редакторы модерируют новости в EasyAdmin. На витрине покупатели находят товары, собирают корзину, оформляют заказы и просматривают историю покупок. API Gateway направляет публичные запросы в основное Symfony-приложение и в сервисы каталога и корзины.

Код основного Symfony-приложения находится в каталоге `symfony`.

### Результаты нагрузочных тестов

| Стенд и источник | Зафиксированный результат | Материалы |
| --- | --- | --- |
| Docker Compose · Grafana | В среднем **≈1 750 HTTP-запросов/с** на стабильном участке прогона. | [Снимок дашборда Grafana](<docs/images/test dashboard-1790239018436.png>) |
| Docker Compose `load_test` · k6 | В среднем **525,54 HTTP-запроса/с**, **p95 307,64 мс**, **0,00% HTTP-ошибок**. Смешанная нагрузка на каталог, корзину и оформление заказа с 300 виртуальными пользователями. Итоговый замер Task 9: каталог работал на PostgreSQL без Elasticsearch, до дополнительной настройки постоянных соединений в Task 10. | [Результаты прогона Task 9](#%D1%80%D0%B5%D0%B7%D1%83%D0%BB%D1%8C%D1%82%D0%B0%D1%82-%D0%BF%D1%80%D0%BE%D0%B8%D0%B7%D0%B2%D0%BE%D0%B4%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8-task-9) |
| Kubernetes · Grafana | **≈1 400 RPS** на наблюдаемом пике. Дашборд показывает задержки, очереди PHP-FPM и готовые Pod при масштабировании через HPA. | [Снимок дашборда Grafana](<symfony/docs/images/11 task Symfony services _ Kubernetes _ Combined-1793541598970.png>) |
| Kubernetes · Elasticsearch Logs и Kibana | **≈1 300–1 500 завершённых запросов Gateway/с** по HTTP access-логам в более позднем прогоне с повышенной конкурентной нагрузкой. | [Отчёт прогона](symfony/docs/task-11.md#%D0%B4%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D0%BF%D1%80%D0%BE%D0%B3%D0%BE%D0%BD-%D1%81-%D0%BF%D0%BE%D0%B2%D1%8B%D1%88%D0%B5%D0%BD%D0%BD%D0%BE%D0%B9-%D0%BA%D0%BE%D0%BD%D0%BA%D1%83%D1%80%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B9-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%BE%D0%B9) · [Снимок Kibana из более раннего прогона](<symfony/docs/images/11 task kuber RPS.png>) |

**Аппаратный ориентир (1,00×)** — Intel Core i9-13900KF, Ubuntu 22.04 под WSL2. В отчёте приведены замеры CPU и памяти в Sysbench, диска в FIO и отдельный тест на двух потоках для сравнения со стендами на 2 vCPU. [Бенчмарк и методика сравнения стендов](docs/performance/hardware-benchmark.md#normalized-machine-comparison)

[Мониторинг и сценарии k6](#%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-%D0%B8-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D1%87%D0%BD%D0%BE%D0%B5-%D1%82%D0%B5%D1%81%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5) · [Мониторинг Kubernetes и HTTP-логи](#%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3-kubernetes)

### Обзор

При оформлении заказа сервис корзины и заказов обращается к сервису каталога по gRPC для списания остатков. Каталог сохраняет снимок каждого купленного товара. В позиции заказа хранятся цена покупки и ссылка на снимок, поэтому даже после изменений в каталоге покупатель видит в заказе прежние название, изображение и цену.

API отдает новости, аутентификацию, текущего пользователя и уведомления в зоне `api/v1`. Админка EasyAdmin управляет пользователями, группами, новостями, статусами и другими административными данными. Модерация новостей выполняется через админку, а перевод новости в статус `on_moderation` создает уведомления для администраторов.

### Возможности проекта

**Аутентификация**

- JWT-аутентификация с access tokens, refresh tokens, HttpOnly cookie, CSRF-защитой для небезопасных API-методов, ограничением попыток логина и проверкой Cloudflare Turnstile.
**Новости и модерация**

- API новостей со списком и детальной ручкой, пагинацией, сортировкой, serialization groups и правилами видимости по текущему пользователю.
- API уведомлений для чтения, отметки прочитанными и удаления уведомлений текущего пользователя.
- Админка EasyAdmin для управления пользователями, группами, новостями, статусами и связанными данными.
- Процесс модерации, где новость при переходе в статус `on_moderation` уведомляет администраторов по email и через внутренние уведомления.
**Интернет-магазин**

- Поиск по каталогу и фильтрация по категории, цене и наличию.
- Гостевая корзина с переносом товаров в корзину аккаунта после входа.
- Оформление заказа и просмотр его состава и цен покупки в истории заказов.

**Окружение разработки**

- Docker Compose окружение с PostgreSQL, Symfony CLI, Swagger UI, миграциями, фикстурами и командами для локальной разработки.

### Текущий статус

- Настроено локальное окружение на Docker
- Swagger UI доступен для `api/v1`
- OpenAPI-спецификация генерируется автоматически во время запроса
- Подготовлены JWT-аутентификация, refresh tokens, logout и CSRF
- Доступны API-ручки списка и детальной страницы новости
- Доступны API-ручки уведомлений для аутентифицированных пользователей
- Модерация новостей через EasyAdmin может уведомлять администраторов
- Оформление завершается созданием заказа в статусе `pending`. Оплата и доставка запланированы.

### Frontend-приложение
Клиентское приложение на React и Refine объединяет экраны новостей и уведомлений с витриной магазина. Покупатель может собрать корзину без авторизации и войти в аккаунт для оформления заказа.

[Репозиторий фронтенда](https://github.com/ivanserg0692/symfony2026-frontend)

### Скриншоты frontend
![Список новостей frontend](symfony/docs/images/frontend/news_list.png)

![Список уведомлений frontend](symfony/docs/images/frontend/notification_list.png)

#### Витрина магазина

*Каталог с фильтрами товаров*

![Каталог с фильтрами товаров](symfony/docs/images/frontend/storefront/catalog.jpg)

*Цена и наличие на странице товара*

![Цена и наличие на странице товара](symfony/docs/images/frontend/storefront/product.jpg)

*Состав гостевой корзины*

![Состав гостевой корзины](symfony/docs/images/frontend/storefront/guest-cart.jpg)

*Проверка количества товаров и суммы перед оформлением заказа*

![Проверка количества товаров и суммы перед оформлением заказа](symfony/docs/images/frontend/storefront/checkout.jpg)

[Подробное руководство по витрине](symfony/docs/storefront.md#русский) · [Русское руководство в репозитории фронтенда](https://github.com/ivanserg0692/symfony2026-frontend/blob/8a747dc9471d3d97c7de63dc80a8fba44e90ed09/docs/storefront.ru.md)

### Об авторе

При реализации оформления заказов я разделил ответственность между двумя сервисами. Каталог отвечает за остатки и снимки товаров, а сервис корзины и заказов хранит позиции заказа и цены покупки. Для истории заказов я использовал ту же границу: сервис проверяет право пользователя на просмотр заказа и одним gRPC-запросом получает снимки купленных товаров.

## Архитектура и технологический стек

### Архитектура сервисов

Публичная REST/HTTP-точка входа находится на уровне API Gateway. Endpoints backend-сервисов остаются внутренними сервисными контрактами, а внешние клиентские маршруты определяются на уровне gateway.

<!-- plantuml src="symfony/docs/plantuml/service-architecture/components.puml" alt="Обзор архитектуры сервисов" out="symfony/docs/images/plantuml/service-architecture/components.png" -->
![Обзор архитектуры сервисов](symfony/docs/images/plantuml/service-architecture/components.png)
<!-- /plantuml -->

<!-- plantuml src="symfony/docs/plantuml/service-architecture/request-workflow.puml" alt="Workflow внешнего API-запроса" out="symfony/docs/images/plantuml/service-architecture/request-workflow.png" -->
![Workflow внешнего API-запроса](symfony/docs/images/plantuml/service-architecture/request-workflow.png)
<!-- /plantuml -->

#### API Gateway

Сервис `api-gateway` является публичной REST/HTTP-точкой входа для клиентских приложений. Он реализован на nginx и маршрутизирует внешние запросы `/api/v1/...` во внутренние routes Symfony, Catalog и Cart services.

Маршрутизация gateway описывается в `api-gateway/routes.json`. Базовые публичные OpenAPI-метаданные вынесены отдельно в `api-gateway/openapi-header.json`, чтобы общие поля OpenAPI можно было менять без правки route manifest и generated files.

Команда `npm run gateway:generate` пересобирает оба gateway artifact из одной source configuration:

- nginx route config: `api-gateway/nginx/snippets/generated-api-gateway-routes.conf`;
- публичный Gateway OpenAPI contract: `symfony/public/api-gateway/openapi.json`.

Реализация генератора находится в `scripts/generate-api-gateway.mjs`. Общие nginx proxy/auth настройки находятся в `api-gateway/nginx/snippets/`.

OpenAPI-спеки сервисов остаются внутренними source contracts. Сгенерированная Gateway OpenAPI spec является публичным клиентским контрактом.

### Области приложения

| Область | Назначение |
| --- | --- |
| Public API | JSON-ручки для аутентификации, новостей, уведомлений, корзины и чтения заказов. |
| Catalog service | Граница каталога, которая владеет товарами, элементами каталога, ценами, атрибутами, изображениями, остатками и product snapshots. |
| Cart and Orders | Граница корзины и заказов, которая владеет активными корзинами, созданием заказов, позициями заказа, ценами позиций и ответами заказов для аутентифицированного пользователя. |
| gRPC integration | Внутренние сервисные контракты для checkout-списания остатков и доверенного batch-чтения product snapshots. |
| Checkout flow | Сценарий создания заказа, который выполняет финальное списание остатков, хранит цены позиций в `OrderItem` и связывает позиции заказа с неизменяемыми snapshots из Catalog. |
| Swagger/OpenAPI | Runtime API-контракт для маршрутов, соответствующих `^/api/v1`. |
| EasyAdmin | Back-office интерфейс для администраторов. Он не представлен в Swagger как API-ручки. |
| Internal workflows | Doctrine listeners, Messenger messages, Mailer, Notifier logic и проверки консистентности заказов, которые реагируют на изменения состояния приложения. |
| Console tooling | Bootstrap- и maintenance-команды: JWT keys, admin sync, migrations, fixtures и cleanup refresh tokens. |

### Каталог исходников

Файлы проекта монтируются из каталога `symfony` в `/workspace` внутри контейнера.

### Структура проекта

- `symfony` содержит кодовую базу приложения Symfony
- `docker` хранит Docker-файлы проекта
- `docker-compose.yml` описывает локальную контейнерную среду разработки

### Технологический стек и назначение компонентов

| Компонент | Назначение |
| --- | --- |
| PHP `8.4+` | Среда выполнения Symfony-приложения. |
| Symfony Framework Bundle `8.0.8` | Ядро приложения, контейнер сервисов, маршрутизация и конфигурация. |
| Symfony Runtime `8.0.8` | Загружает приложение через Symfony Runtime и выравнивает точки входа. |
| Symfony Console `8.0.8` | Дает CLI-команды для обслуживания проекта, миграций, фикстур и служебных задач. |
| Symfony Asset `8.0.8` | Генерирует пути к статическим ресурсам для админки и страниц документации. |
| Symfony Dotenv `8.0.8` | Загружает локальные переменные окружения из `.env` файлов. |
| Symfony YAML `8.0.8` | Читает YAML-конфигурацию. |
| Symfony Security Bundle `8.0.8` | Отвечает за firewalls, access control, authenticators, voters и авторизацию пользователей. |
| Symfony Validator `8.0.8` | Валидирует DTO запросов и данные entity/form. |
| Symfony Serializer `8.0.8` | Сериализует API-ответы и управляет выводом через serialization groups. |
| Symfony Rate Limiter `8.0.8` | Ограничивает повторные попытки логина. |
| Symfony Property Access `8.0.8` | Читает и записывает свойства объектов для форм, сериализаторов и интеграций Symfony. |
| Symfony Property Info `8.0.8` | Извлекает информацию о типах свойств для сериализации, валидации и API-документации. |
| Symfony Monolog Bundle `4.0.2` | Интегрирует Monolog-логирование в Symfony. |
| Symfony Messenger `8.0.8` | Обрабатывает сообщения приложения и асинхронные задачи. |
| Symfony AMQP Messenger `8.0.6` | Добавляет AMQP-транспорт для очередей Messenger. |
| Symfony Mailer `8.0.8` | Отправляет email-сообщения приложения. |
| Symfony Notifier `8.0.8` | Отправляет уведомления через настроенные каналы. |
| Doctrine ORM `3.6.3` | Маппит entity и сохраняет данные приложения. |
| Doctrine Bundle `3.2.2` | Интегрирует Doctrine ORM и DBAL в Symfony. |
| Doctrine Migrations Bundle `4.0.0` | Управляет миграциями схемы базы данных. |
| Doctrine Fixtures Bundle `4.3.1` | Загружает seed-данные для разработки и тестов. |
| PostgreSQL | Основная реляционная база данных. |
| EasyAdmin Bundle `5.0.6` | Дает административную панель для пользователей, групп, новостей, статусов и связанных сущностей. |
| LexikJWTAuthenticationBundle `3.2.0` | Выпускает и проверяет access JWT для API. |
| GesdinetJWTRefreshTokenBundle `2.0.0` | Хранит, ротирует, обновляет, отзывает и очищает refresh tokens. |
| PixelOpen Cloudflare Turnstile Bundle `0.5.0` | Проверяет Cloudflare Turnstile token перед продолжением логина. |
| NelmioCorsBundle `2.6.1` | Добавляет CORS-заголовки для браузерных клиентов с cross-origin API запросами. |
| Nelmio ApiDoc Bundle `5.9.5` | Генерирует API-документацию из маршрутов, атрибутов и схем. |
| Swagger-PHP `5.8.3` | Дает OpenAPI-атрибуты, используемые в API-документации. |
| Pagerfanta `4.8.0` | Отвечает за пагинированные API-ответы. |
| Pagerfanta Doctrine ORM Adapter `4.7+` | Связывает Doctrine-запросы с пагинацией Pagerfanta. |
| Gedmo Doctrine Extensions `3.22.0` | Дает переиспользуемые Doctrine-поведения. |
| StofDoctrineExtensionsBundle `1.15.3` | Интегрирует Gedmo Doctrine Extensions в Symfony. |
| phpDocumentor Reflection DocBlock `6.0.3` | Читает PHPDoc-метаданные для framework- и documentation-инструментов. |
| PHPStan PHPDoc Parser `2.3.2` | Парсит PHPDoc-типы для метаданных и поддержки документации. |
| Twig CSS Inliner Extra `3.24.0` | Встраивает CSS в HTML, отрендеренный Twig, в основном для email-шаблонов. |
| Twig Inky Extra `3.24.0` | Добавляет поддержку Inky-разметки для email-шаблонов Twig. |
| FakerPHP Faker `1.24.1` | Генерирует фейковые данные для фикстур и локальной разработки. |
| Symfony Maker Bundle `1.67.0` | Генерирует Symfony boilerplate во время разработки. |
| Symfony Debug Bundle `8.0.8` | Добавляет отладочные инструменты в dev-окружении. |
| Symfony Web Profiler Bundle `8.0.8` | Дает Symfony profiler toolbar и диагностику запросов в dev-окружении. |
| Symfony Stopwatch `8.0.8` | Измеряет время выполнения кода для профилирования и диагностики. |
| Symfony Flex `2.10.0` | Управляет Symfony recipes при установке и обновлении зависимостей. |
| Docker Compose | Запускает локальные сервисы разработки. |

## Запуск и настройка

### Внешние зависимости

Установите следующие инструменты на машине, где выполняются соответствующие команды проекта:

| Инструмент | Назначение |
|---|---|
| Docker | Собирает образы и запускает контейнеры. |
| Docker Compose | Запускает существующие Compose-окружения. |
| `kubectl` | Подготавливает доступ к cluster и управляет Secret и Jobs обслуживания. |
| Helm | Устанавливает, обновляет и откатывает Kubernetes release. |
| OpenSSL | Проверяет пару JWT-ключей Auth во время bootstrap. |
| `kind` | Нужен только для локального Kubernetes runtime. |
| `k3s` | Проверяется только при выборе k3s runtime. |

Запустите `npm run prerequisites:check` после выбора окружения: `set:dev` и `set:load-test` проверяют kind, а конфигурация `prod` по умолчанию — существующий Kubernetes cluster. Для k3s укажите `K8S_RUNTIME=k3s` в конфигурации выбранного окружения. Команда ничего не устанавливает.

### Запуск через Docker Compose

Production является Compose-окружением по умолчанию. Development и load-test подключаются явно через соответствующие environment override-файлы. Сначала активируйте один контекст в текущем терминале, а затем используйте обычные команды `docker compose` и универсальные npm-команды.

| Окружение | Compose project | PHP runtime | Конфигурация |
|---|---|---|---|
| Production (по умолчанию) | `symfony2026` | Обычная боевая нагрузка; PHP-FPM с Nginx и OPcache; `APP_ENV=prod`, `APP_DEBUG=0` | `.env.compose`, `.env`, `.env.local`, `docker-compose.yml` |
| Тест производительности | `symfony2026-load-test` | Изолированные замеры с production-like поведением PHP и без development-диагностики; `APP_ENV=prod`, `APP_DEBUG=0` | `.env.compose`, `.env`, `.env.local`, `.env.load_test`, `docker-compose.yml`, `docker-compose.load-test.yml` |
| Development | `symfony2026-dev` | Symfony CLI, подробные логи приложения, Symfony profiler и Xdebug; `APP_ENV=dev`, `APP_DEBUG=1` | `.env.compose`, `.env`, `.env.local`, `.env.dev`, `docker-compose.yml`, `docker-compose.dev.yml` |

`COMPOSE_PROJECT_NAME` создает отдельный Compose project, сгенерированные сети и именованные volumes для каждого окружения. При этом используются одинаковые явные имена контейнеров и host ports, поэтому перед запуском другого окружения текущее нужно остановить. До закрытия текущей shell-сессии или загрузки другого контекста активными остаются только управляющие переменные Compose и selector-переменные окружения.

В репозитории предусмотрены npm-команды, которые автоматически загружают необходимые environment-файлы и открывают настроенный интерактивный shell:

```bash
npm run set:prod
npm run set:dev
npm run set:load-test
```

Каждая команда загружает `.env.compose`, а для development или тестирования производительности — соответствующий selector override. Затем `COMPOSE_ENV_FILES` указывает Docker Compose прочитать `.env` и `.env.local` для подстановки переменных; значения из `.env.local` имеют более высокий приоритет. Секреты из `.env.local` не экспортируются в интерактивный shell: они попадают только в Compose и в явно получающие их сервисы. Запущенные внутри этого shell команды `docker compose`, `npm run db:migrate`, `npm run db:fixtures` и другие универсальные скрипты используют выбранные Compose project и конфигурацию. Эти helper-команды только выбирают окружение и сами не собирают и не запускают контейнеры. Выполните `exit`, чтобы закрыть настроенный shell и вернуться в предыдущий контекст терминала.

Подготовьте `.env` и запустите production из корня репозитория:

```bash
cp .env.example .env
set -a
. ./.env.compose
set +a
unset COMPOSE_PROJECT_NAME COMPOSE_FILE
docker compose up --build -d
```

Остановите production, соберите development PHP image и запустите development:

```bash
docker compose down
set -a
. ./.env.compose
. ./.env.dev
set +a
docker compose build symfony-cli
docker compose up -d
```

Остановите development:

```bash
docker compose down
```

Перед запуском load-test или общих скриптов базы данных активируйте load-test-контекст:

```bash
set -a
. ./.env.compose
. ./.env.load_test
set +a
docker compose up -d
npm run db:migrate
npm run db:fixtures
```

Команды активации нужно повторять в каждом новом терминале. `set +a` только отключает автоматический экспорт следующих присваиваний и не удаляет уже загруженные управляющие и selector-переменные Compose. Не подключайте `.env.local` напрямую к интерактивному shell.

Откройте shell внутри production CLI container:

```bash
docker compose exec symfony-cli bash
```

Symfony CLI и Composer установлены в development image. Запускайте их в development так:

```bash
docker compose run --rm symfony-cli symfony --help
docker compose run --rm symfony-cli composer install
```

PHP console commands работают в обоих images. Следующие команды по умолчанию выполняются в production:

```bash
docker compose run --rm symfony-cli php bin/console about
docker compose run --rm symfony-cli php bin/console cache:clear
```

Очистите Symfony cache во всех приложениях с лимитом памяти PHP 1 GB, затем перезапустите все PHP-ноды для сброса их runtime cache:

```bash
npm run docker:cache:clear:php
```

После обновления application code перезапустите только PHP-ноды:

```bash
npm run docker:restart:php
```

После изменения переменных окружения или Compose-конфигурации пересоздайте весь активный стек:

```bash
npm run docker:recreate
```

Эти команды используют Compose-окружение, уже активированное в текущей shell-сессии, и сами не загружают `.env`-файлы.

После установки зависимостей инициализируйте JWT-ключи:

```bash
docker compose exec -T symfony-cli bash bin/init-jwt
```

#### Профили окружения

Проект предоставляет три стандартных runtime-профиля. Production является Compose-окружением по умолчанию и использует image target `prod` с PHP-FPM, Nginx, OPcache, `APP_ENV=prod` и `APP_DEBUG=0`. Для нагрузочного тестирования предусмотрен отдельный performance-test профиль: он использует `.env.load_test` и `docker-compose.load-test.yml`, сохраняет production-like поведение PHP без development-диагностики и запускается как изолированный Compose project `symfony2026-load-test`. Development подключается через `.env.dev` и `docker-compose.dev.yml`; он использует image target `dev` с Symfony CLI, Composer, Xdebug, Symfony profiler, подробными логами приложения, `APP_ENV=dev` и `APP_DEBUG=1`.

```bash
# Production
set -a
. ./.env
set +a
docker compose up -d
docker compose down

# Development
set -a
. ./.env
. ./.env.dev
set +a
docker compose up -d
docker compose down
```

### Multi-stage сборка PHP image

Общий PHP Dockerfile отделяет компиляцию extensions от итоговых runtime images. Общие extensions собираются один раз, production получает OPcache, development получает Xdebug, а в финальные targets копируются только необходимые собранные artifacts и runtime libraries.

<!-- plantuml src="symfony/docs/plantuml/php-multi-stage-build-ru/stages.puml" alt="Multi-stage сборка PHP image" out="symfony/docs/images/plantuml/php-multi-stage-build-ru/stages.png" -->
![Multi-stage сборка PHP image](symfony/docs/images/plantuml/php-multi-stage-build-ru/stages.png)
<!-- /plantuml -->

| Target | Содержимое runtime | Намеренно исключено |
| --- | --- | --- |
| `prod` | PHP-FPM, Nginx, RoadRunner, Composer, общие extensions, OPcache и требуемые shared libraries | Xdebug, Symfony CLI, компиляторы, headers и `*-dev` packages |
| `dev` | Общий runtime и extensions, Xdebug, Composer, Symfony CLI, Git и development utilities | Production-only конфигурация OPcache и Nginx runtime |

Проектные ссылки:

- [Подробная документация multi-stage сборки PHP](symfony/docs/php-multi-stage-build.md)
- [PHP Dockerfile](docker/php-symfony-cli/Dockerfile)
- [Production Compose configuration](docker-compose.yml)
- [Development Compose override](docker-compose.dev.yml)
- [Production OPcache configuration](docker/php-symfony-cli/opcache-prod.ini)
- [Production PHP-FPM configuration](docker/php-symfony-cli/php-fpm-prod.conf)
- [Production Nginx configuration](docker/php-symfony-cli/nginx-prod.conf)
- [Development Xdebug configuration](docker/php-symfony-cli/xdebug.ini)
- [PlantUML source](symfony/docs/plantuml/php-multi-stage-build-ru/stages.puml)
- [Pull Request 13](https://github.com/ivanserg0692/symfony2026/pull/13)

### Включенные инструменты

Образ содержит `symfony`, `php` и `composer`.

### Git-идентичность

Укажите git-идентичность в `.env`, если планируете git-операции внутри контейнера:

```env
GIT_AUTHOR_NAME="Your Name"
GIT_AUTHOR_EMAIL="you@example.com"
GIT_COMMITTER_NAME="Your Name"
GIT_COMMITTER_EMAIL="you@example.com"
```

### Настройка Doctrine и базы данных

В репозитории есть общие database maintenance scripts для всех Symfony-сервисов с Doctrine, перечисленных в `DATABASE_SERVICE_TARGETS` в корневом `.env`.

Запускайте обслуживание баз через npm scripts из корня репозитория:

```bash
npm run db:create
npm run db:status
npm run db:migrate
npm run db:init
npm run db:fixtures
```

Для development сначала активируйте его Compose-контекст, а затем используйте те же database scripts:

```bash
set -a
. ./.env
. ./.env.dev
set +a
npm run db:init
npm run db:migrate
```

`db:init` создает отсутствующие базы и затем применяет миграции. `db:fixtures` загружает fixtures отдельно и специально не включен в `db:init`, потому что может перезаписать development-данные. После загрузки фикстур Catalog команда `db:fixtures` запускает полную переиндексацию каталога в Elasticsearch и переходит к фикстурам Cart только после ее успешного завершения. Для большого каталога это может занять несколько минут.

Поднимите PostgreSQL и создайте базу, если она еще не существует:

```bash
docker compose up -d database
docker compose exec -T symfony-cli php bin/console doctrine:database:create --if-not-exists
docker compose exec -T symfony-cli php bin/console doctrine:migrations:status
```

Сгенерируйте и примените миграции:

```bash
docker compose exec -T symfony-cli php bin/console make:migration
docker compose exec -T symfony-cli php bin/console doctrine:migrations:migrate --no-interaction
```

Быстрая проверка подключения к базе:

```bash
docker compose exec -T symfony-cli php bin/console dbal:run-sql "SELECT 1"
```

Запустите локальный Symfony web server:

```bash
docker compose up --build symfony-web
```

Откройте приложение в браузере:

```text
http://localhost:8000
```

Чтобы смотреть логи production web server, используйте:

```bash
docker compose logs -f symfony-web
```

### Запуск через Kubernetes

Kubernetes развёртывается через chart `kubernetes/helm/symfony2026`. Compose сохраняет прежние bind mounts и workflows. Перед развёртыванием синхронизируйте проверяемый файл Helm values командой `npm run k8s:config:sync`, а Secret только в кластере командой `npm run k8s:secrets:sync`; затем `npm run k8s:deploy` при необходимости загружает образы и выполняет Helm upgrade/install. Для повторного deploy манифестов без загрузки образов, уже доступных cluster, используйте `npm run k8s:deploy:manifests`. Сборка образов, локальный kind и registry-вариант, JWT bootstrap, Jobs, reindex, масштабирование и три независимых Kubernetes dashboard описаны в [инструкции по Kubernetes](kubernetes/README.md). Это основной Kubernetes dashboard, порт исходного Docker dashboard и объединённый dashboard. Исходный Docker dashboard остаётся отдельным.

<!-- plantuml src="symfony/docs/plantuml/kubernetes-ru/deployment-dependencies.puml" alt="Зависимости развёртывания Kubernetes" out="symfony/docs/images/plantuml/kubernetes-ru/deployment-dependencies.png" -->
![Зависимости развёртывания Kubernetes](symfony/docs/images/plantuml/kubernetes-ru/deployment-dependencies.png)
<!-- /plantuml -->

## Прикладные сценарии

### Модерация в админке и уведомления

Статусы новостей меняются через EasyAdmin, а не через публичную API-ручку. Поэтому процесс смены статуса описан здесь, а не как отдельная операция Swagger.

Когда новость создается в статусе `on_moderation` или существующая новость переходит из другого статуса в `on_moderation`, Doctrine listener ставит эту новость в очередь до завершения database flush. После flush notifier находит администраторов, собирает moderation notification, отправляет email со ссылкой на страницу редактирования в EasyAdmin и отправляет внутренние уведомления через Symfony Notifier и Messenger.

Получатели уведомлений определяются приложением среди администраторов, а не передаются через API-запрос. API уведомлений только позволяет аутентифицированным пользователям читать, помечать прочитанными и удалять уже созданные для них уведомления.

### Экспорт новостей и batch-обработка

Task 5 добавляет запуск экспорта новостей из админки и подготовку CSV-файлов через Messenger, RabbitMQ и S3-совместимое хранилище. Администратор запускает экспорт для выбранных новостей или для всего списка. Приложение создает `MessengerBatch` и связанный `NewsExport`, отправляет по одному `ExportNewsMessage` на каждую новость и хранит общий прогресс в таблице batch.

Handler экспорта использует batch-обработку Symfony Messenger, поэтому несколько сообщений с новостями обрабатываются одним шагом. Он загружает новости одним запросом на chunk, пишет упорядоченные CSV chunk-файлы в MinIO/S3, подтверждает успешные jobs и сохраняет корректную retry-семантику без повторного увеличения счетчика выполненных задач. Когда все jobs завершены, финальное сообщение объединяет chunk-файлы в итоговый CSV и удаляет временные chunks.

<!-- plantuml src="symfony/docs/plantuml/news-export-ru/pipeline.puml" alt="Пайплайн batch-экспорта новостей" out="symfony/docs/images/plantuml/news-export-ru/pipeline.png" -->
![Пайплайн batch-экспорта новостей](symfony/docs/images/plantuml/news-export-ru/pipeline.png)
<!-- /plantuml -->

<!-- plantuml src="symfony/docs/plantuml/news-export-ru/components.puml" alt="Компоненты экспорта новостей" out="symfony/docs/images/plantuml/news-export-ru/components.png" -->
![Компоненты экспорта новостей](symfony/docs/images/plantuml/news-export-ru/components.png)
<!-- /plantuml -->

### Домен интернет-магазина

[Руководство по витрине](symfony/docs/storefront.md) · [Идеи развития проекта](BACKLOG.md)

В проекте также есть домен интернет-магазина, разделенный между основным Symfony-приложением и Catalog service. Catalog service владеет товарами, элементами каталога, ценами, атрибутами, изображениями, остатками и неизменяемыми product snapshots. Cart and Orders владеет корзинами пользователей, созданием заказов, позициями заказа, ценами позиций и чтением заказов аутентифицированного пользователя.

Checkout списывает остатки через gRPC inventory-контракт Catalog service. Во время списания Catalog создает product snapshots, а Cart and Orders сохраняет в каждом `OrderItem` только ссылку `productSnapshotId`. Исторические ответы заказов должны строиться по этим snapshots, а не по текущим данным товара, поэтому переименование, отключение, изменение цены или удаление текущего товара не переписывает уже созданные заказы.

Product snapshots не отдаются через отдельную публичную REST-ручку. Cart and Orders сначала авторизует аутентифицированного пользователя относительно запрошенного заказа, собирает snapshot IDs только из позиций этого заказа и затем одним доверенным batch gRPC-вызовом запрашивает эти snapshots у Catalog. Цены позиций заказа остаются в `OrderItem`; snapshots сохраняют историческое представление товара.

Текущая реализация checkout создает заказ и оставляет его в статусе `pending`. Сервисы доставки и оплаты пока не реализованы. Дальнейшее движение заказа планируется как асинхронный workflow через RabbitMQ/Messenger: сообщения о создании заказа будут обрабатываться payment- и delivery-handler-ами, а они уже будут переводить заказ в следующие статусы после успешной обработки.

<!-- plantuml src="symfony/docs/plantuml/store-domain/relations.puml" alt="Связи домена интернет-магазина" out="symfony/docs/images/plantuml/store-domain/relations.png" -->
![Связи домена интернет-магазина](symfony/docs/images/plantuml/store-domain/relations.png)
<!-- /plantuml -->

<!-- plantuml src="symfony/docs/plantuml/store-domain/workflow.puml" alt="Workflow интернет-магазина" out="symfony/docs/images/plantuml/store-domain/workflow.png" -->
![Workflow интернет-магазина](symfony/docs/images/plantuml/store-domain/workflow.png)
<!-- /plantuml -->

### gRPC-контракты и сервисные сценарии

Внутренние gRPC-контракты хранятся отдельно от сгенерированных PHP-файлов и описаны в [grpc-contracts/README.md](grpc-contracts/README.md). Текущий source контракта Catalog Service: [grpc-contracts/catalog/v1/inventory.proto](grpc-contracts/catalog/v1/inventory.proto).

Task 7 фиксирует архитектуру backend-сервисов, а Task 7.2 описывает Cart/Order integration work:

- Архитектурная задача: [symfony/docs/task-7.md](symfony/docs/task-7.md)
- Задача Cart/Order gRPC: [symfony/docs/task-7.2.md](symfony/docs/task-7.2.md)
- Результат MR Task 7.2 EN: [symfony/docs/mr-task-7.2-en.md](symfony/docs/mr-task-7.2-en.md)
- Результат MR Task 7.2 RU: [symfony/docs/mr-task-7.2-ru.md](symfony/docs/mr-task-7.2-ru.md)
- Entity Catalog Service EN: [catalog-service/docs/entities-summary-en.md](catalog-service/docs/entities-summary-en.md)
- Entity Catalog Service RU: [catalog-service/docs/entities-summary-ru.md](catalog-service/docs/entities-summary-ru.md)
- Таблицы Catalog Service EN: [symfony/docs/catalog-service-tables-en.md](symfony/docs/catalog-service-tables-en.md)
- Таблицы Catalog Service RU: [symfony/docs/catalog-service-tables-ru.md](symfony/docs/catalog-service-tables-ru.md)

<!-- plantuml src="symfony/docs/plantuml/grpc-contracts/order-snapshot-flow.puml" alt="Order product snapshot gRPC flow" out="symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png" -->
![Order product snapshot gRPC flow](symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png)
<!-- /plantuml -->

### Индексация каталога в Elasticsearch

Catalog Service поддерживает производный Elasticsearch-индекс товаров в актуальном состоянии через transactional outbox, Symfony Messenger и durable RabbitMQ-очередь. Incremental message содержит только ID `CatalogElement`; handler читает последний полный агрегат и использует тот же builder документа, что и full reindex. Повторная доставка безопасна, а failed messages остаются доступны для retry.

Full reindex остаётся отдельным механизмом восстановления. Orchestration останавливает только incremental Elasticsearch worker, при этом бизнес-записи, outbox capture и доставка в RabbitMQ продолжаются. После проверки и атомарного переключения alias `products` накопленные сообщения приводят новый индекс к актуальному состоянию PostgreSQL. При ошибке старый alias остаётся рабочим, а incremental processing безопасно возобновляется.

На скриншоте ниже показан успешный полный rebuild каталога из одного миллиона товаров. Все документы проиндексированы без ошибок отдельных bulk-операций, проверка количества документов пройдена, после чего alias переключён на новый индекс.

| Результат | Значение |
|---|---:|
| Обработано | `1 000 000` |
| Проиндексировано | `1 000 000` |
| Ошибок | `0` |
| Средняя скорость | около `1 792 docs/s` |
| Время выполнения | `00:09:18` |
| Alias переключён | `yes` |

![Полная индексация одного миллиона товаров в Elasticsearch](catalog-service/docs/images/reindex-result.png)

*Подтверждённый результат полной переиндексации одного миллиона товаров каталога.*

Incremental indexing, восстановление outbox/RabbitMQ, координация full reindex, проверка и rollback описаны в [runbook индексации каталога](catalog-service/docs/elasticsearch-reindex.md).

## API и аутентификация

### API Documentation

Документация API для `api/v1` генерируется автоматически во время выполнения Symfony-приложения.

- Формат OpenAPI: `3.0.0`
- Symfony bundle: `nelmio/api-doc-bundle` `v5.9.5`
- Парсер атрибутов: `zircote/swagger-php` `5.8.3`
- UI renderer: `Swagger UI` `v7.0.0`

Доступные endpoints:

```text
http://localhost:8000/api/v1/doc
http://localhost:8000/api/v1/doc.json
```

В документацию попадают только маршруты, соответствующие `^/api/v1`. Экраны EasyAdmin и внутренние побочные эффекты, например процесс уведомлений при модерации новости, не являются отдельными операциями Swagger.

### JWT Authentication

JWT-аутентификация настроена для API и использует файлы ключей в `symfony/config/jwt`.

Для логина включено ограничение запросов: не более `5` неуспешных попыток за `15 минут` на `POST /api/v1/auth/login`.

Для браузерных клиентов access JWT и refresh token могут выдаваться через `HttpOnly` cookie. Доверенные origins для stateless CSRF-проверки задаются через `CSRF_TRUSTED_ORIGINS`, а разрешенные CORS origins — через регулярное выражение `CORS_ALLOW_ORIGIN`, общее для всех Symfony-сервисов.

Стек, который используется для аутентификации:
- `symfony/security-bundle` дает firewall-механику, `access_control`, интеграцию с user provider и точку входа для кастомного аутентификатора логина
- `lexik/jwt-authentication-bundle` `v3.2.0` отвечает за выпуск и проверку access JWT, чтение токена из `Authorization` header или `AUTH_TOKEN` cookie, а также за автоматическую установку access-cookie
- `gesdinet/jwt-refresh-token-bundle` `v2.0.0` реализует refresh-flow, хранит refresh token через Doctrine, делает ротацию токенов и дает консольные команды для очистки и revoke
- `symfony/rate-limiter` `v8.0.8` используется через `login_throttling` для ограничения неуспешных попыток логина
- `symfony/validator` валидирует DTO логина по полям `email`, `password` и `turnstileToken`
- `pixelopen/cloudflare-turnstile-bundle` проверяет Cloudflare Turnstile token до перехода к проверке пароля
- `nelmio/cors-bundle` `v2.6.1` добавляет CORS-заголовки для cross-origin фронта с `credentials: include`
- `doctrine/orm` хранит refresh token в базе и позволяет управлять ими через миграции и cleanup-команды
- `nelmio/api-doc-bundle` и `zircote/swagger-php` документируют auth-ручки в Swagger/OpenAPI

Перед генерацией ключей задайте `JWT_PASSPHRASE` в `app/.env.local`:

```env
JWT_PASSPHRASE=!ChangeMe!
```

Для безопасности браузерных запросов также задайте доверенные CSRF origins списком через запятую и разрешенные CORS origins регулярным выражением:

```env
CSRF_TRUSTED_ORIGINS=http://localhost:3000
CORS_ALLOW_ORIGIN='^https?://(localhost|127\.0\.0\.1)(:[0-9]+)?$'
```

Затем инициализируйте JWT keypair:

```bash
docker compose exec -T symfony-cli bash bin/init-jwt
```

Доступные ручки авторизации:

```text
POST http://localhost:8000/api/v1/auth/login
POST http://localhost:8000/api/v1/auth/refresh
GET  http://localhost:8000/api/v1/auth/me
```

Пример запроса на логин:

```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"password123","turnstileToken":"<turnstile_token>"}'
```

Пример refresh-запроса:

```bash
curl -i -X POST http://localhost:8000/api/v1/auth/refresh \
  -H 'Cookie: refresh_token=<refresh_token>'
```

Очистка невалидных refresh token:

```bash
docker compose -f app/docker-compose.yml exec -T symfony-cli php bin/console gesdinet:jwt:clear
```

Пример cron для периодической очистки:

```cron
0 * * * * cd /home/ivan/symfony2026 && docker compose -f app/docker-compose.yml exec -T symfony-cli php bin/console gesdinet:jwt:clear
```

Пример CORS preflight для cross-origin сценария:

```bash
curl -i -X OPTIONS http://localhost:8000/api/v1/auth/login \
  -H 'Origin: http://localhost:3000' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type'
```

Что проверять:
- в ответе логина есть `Set-Cookie` для `AUTH_TOKEN` и refresh cookie
- refresh-ответ перевыпускает access token и ротирует refresh token
- истекшие и невалидные refresh token можно очистить командой `gesdinet:jwt:clear`
- в cross-origin ответах есть `Access-Control-Allow-Origin` с точным origin фронта
- в cross-origin ответах есть `Access-Control-Allow-Credentials: true`
- браузерные запросы идут с `credentials: 'include'`
- same-origin запросы из Swagger могут работать без CORS-заголовков, это нормально
- на локальном plain `http` браузер может отклонять cookie с `SameSite=None` и `Secure`

### API Endpoints

Таблица API Gateway ниже описывает внешнюю публичную API-поверхность для REST/HTTP клиентов. Она генерируется из Gateway OpenAPI contract.

#### API Gateway Public API

<!-- START api-endpoints service=api-gateway locale=ru sourceType=file source=symfony/public/api-gateway/openapi.json -->
| Method | Path | Описание из OpenAPI |
| --- | --- | --- |
| `GET` | `/api/v1/auth/csrf` | Issue CSRF token for auth endpoints |
| `POST` | `/api/v1/auth/login` | Authenticate user and issue JWT token |
| `POST` | `/api/v1/auth/logout` | Logout current user |
| `GET` | `/api/v1/auth/me` | Get current authenticated user |
| `POST` | `/api/v1/auth/refresh` | Refresh JWT access token |
| `GET` | `/api/v1/cart` | Get current cart |
| `DELETE` | `/api/v1/cart` | Clear current cart |
| `POST` | `/api/v1/cart/items` | Add cart item |
| `PATCH` | `/api/v1/cart/items/{itemId}` | Update cart item |
| `DELETE` | `/api/v1/cart/items/{itemId}` | Delete cart item |
| `GET` | `/api/v1/catalog/elements` | List catalog elements |
| `GET` | `/api/v1/catalog/elements/{id}` | Get catalog element |
| `GET` | `/api/v1/catalog/media/{key}` | Get a catalog product photograph |
| `HEAD` | `/api/v1/catalog/media/{key}` | Get catalog photograph headers |
| `GET` | `/api/v1/catalog/sections` | List active catalog sections |
| `GET` | `/api/v1/catalog/sections/{id}` | Get catalog section |
| `GET` | `/api/v1/news` | Paginated list of news. |
| `GET` | `/api/v1/news/{slug}` | News item. |
| `GET` | `/api/v1/notification` | Paginated list of current user notifications. |
| `DELETE` | `/api/v1/notification` | Current user notifications deleted. |
| `GET` | `/api/v1/notification/{id}` | Notification item. |
| `DELETE` | `/api/v1/notification/{id}` | Notification deleted. |
| `PATCH` | `/api/v1/notification/{id}/read` | Notification marked as read. |
| `GET` | `/api/v1/orders` | List orders |
| `POST` | `/api/v1/orders` | Create order |
| `GET` | `/api/v1/orders/{orderId}` | Get order |
| `POST` | `/api/v1/orders/{orderId}/cancel` | Cancel order |
| `GET` | `/api/v1/ping` | Ping API v1 |
| `GET` | `/api/v1/stores` | List active stores |
| `GET` | `/api/v1/stores/{id}` | Get store |
<!-- END api-endpoints service=api-gateway locale=ru -->

Таблицы сервисов ниже описывают внутренние service endpoints, сгенерированные из OpenAPI-контракта каждого сервиса.

#### Symfony API

<!-- START api-endpoints service=symfony locale=ru sourceType=docker source=symfony-cli -->
| Method | Path | Описание из OpenAPI |
| --- | --- | --- |
| `GET` | `/api/v1/auth/csrf` | Issue CSRF token for auth endpoints |
| `POST` | `/api/v1/auth/login` | Authenticate user and issue JWT token |
| `POST` | `/api/v1/auth/logout` | Logout current user |
| `GET` | `/api/v1/auth/me` | Get current authenticated user |
| `POST` | `/api/v1/auth/refresh` | Refresh JWT access token |
| `GET` | `/api/v1/news` | Paginated list of news. |
| `GET` | `/api/v1/news/{slug}` | News item. |
| `GET` | `/api/v1/notification` | Paginated list of current user notifications. |
| `DELETE` | `/api/v1/notification` | Current user notifications deleted. |
| `GET` | `/api/v1/notification/{id}` | Notification item. |
| `DELETE` | `/api/v1/notification/{id}` | Notification deleted. |
| `PATCH` | `/api/v1/notification/{id}/read` | Notification marked as read. |
| `GET` | `/api/v1/ping` | Ping API v1 |
| `GET` | `/api/v1/users` | List users |
<!-- END api-endpoints service=symfony locale=ru -->

#### Catalog Service API

[Фотографии fixtures, импорт в MinIO и URL изображений](catalog-service/docs/fixture-media.md).

<!-- START api-endpoints service=catalog locale=ru sourceType=docker source=catalog-cli -->
| Method | Path | Описание из OpenAPI |
| --- | --- | --- |
| `GET` | `/api/catalog/elements` | List catalog elements |
| `GET` | `/api/catalog/elements/{id}` | Get catalog element |
| `GET` | `/api/catalog/media/{key}` | Get a catalog product photograph |
| `HEAD` | `/api/catalog/media/{key}` | Get catalog photograph headers |
| `GET` | `/api/catalog/sections` | List active catalog sections |
| `GET` | `/api/catalog/sections/{id}` | Get catalog section |
| `GET` | `/api/stores` | List active stores |
| `GET` | `/api/stores/{id}` | Get store |
<!-- END api-endpoints service=catalog locale=ru -->

#### Cart Service API

<!-- START api-endpoints service=cart locale=ru sourceType=docker source=cart-cli -->
| Method | Path | Описание из OpenAPI |
| --- | --- | --- |
| `GET` | `/api/cart` | Get current cart |
| `DELETE` | `/api/cart` | Clear current cart |
| `POST` | `/api/cart/items` | Add cart item |
| `PATCH` | `/api/cart/items/{itemId}` | Update cart item |
| `DELETE` | `/api/cart/items/{itemId}` | Delete cart item |
| `GET` | `/api/orders` | List orders |
| `POST` | `/api/orders` | Create order |
| `GET` | `/api/orders/{orderId}` | Get order |
| `POST` | `/api/orders/{orderId}/cancel` | Cancel order |
<!-- END api-endpoints service=cart locale=ru -->

## Мониторинг и производительность

### Мониторинг и нагрузочное тестирование

Production-окружение Docker включает Prometheus и Grafana для мониторинга API Gateway, сервисов приложения, баз данных PostgreSQL, пулов PHP-FPM и ресурсов хоста. Метрики собираются через Node Exporter, Nginx VTS Exporter, PostgreSQL Exporter и PHP-FPM Exporter. Для `symfony-web`, `catalog-web` и `cart-web` PHP-FPM Exporter публикует число принятых соединений; active, idle, total и maximum-active processes; текущий и максимальный размер listen queue и его capacity; max-children hits и slow requests; состояние процесса, длительность запроса, CPU, память и число запросов по процессам; uptime, health и scrape failures.

Дашборд Grafana показывает RPS, HTTP-статусы и ошибки, задержки p50/p95/p99, использование CPU и памяти, состояние файловой системы и дисков, сетевой трафик и операции PostgreSQL. PHP-FPM-панель сейчас визуализирует active, idle и total processes, а также listen queue по каждому сервису. Нагрузочные сценарии k6 выполняются через публичный API Gateway и охватывают просмотр каталога, работу с корзиной, оформление заказа и смешанный трафик.

![Дашборд мониторинга Grafana](docs/images/task-8-monitoring-overview.png)

#### Текущий performance baseline

После последних оптимизаций приложения и инфраструктуры зафиксированный стабильный baseline нагрузочного тестирования составляет в среднем примерно **1 750 запросов/с** при `PHP_FPM_MAX_CHILDREN=120` в конфигурации измеренного прогона. Это текущий зафиксированный стабильный результат на использованной тестовой инфраструктуре, а не абсолютный максимум или универсальный предел системы.

На снимке Grafana последнее отображаемое значение доли внешних HTTP-ответов 4xx/5xx составляет **0,00287%** по скользящему окну 5 минут; это не итоговый error rate прогона k6. Throughput API Gateway и Symfony оставался согласованным на плато около 1,7k RPS, а динамика p50/p95/p99 latency приложения — стабильной после выхода на нагрузку. Grafana сопоставляет эти данные с CPU и system load, а также описанными выше метриками процессов и listen queue PHP-FPM.

![Текущий стабильный throughput нагрузочного теста](<docs/images/task 10.png>)

На этом фрагменте дашборда показаны RPS по endpoint (слева сверху), общий входящий RPS (справа сверху), загрузка CPU (слева снизу) и сравнение RPS Gateway и Symfony (справа снизу). Около 16:30 общий трафик растёт примерно с 1,5k до плато около 1,7k RPS; линии Gateway и Symfony остаются близкими, а загрузка CPU на плато — примерно ровной. Причину снижения линий у правого края по одному снимку установить нельзя.

[Открыть полный снимок дашборда нагрузочного тестирования Grafana](<docs/images/test dashboard-1790239018436.png>)

Как читать дашборд:

| Сигнал | Панель Grafana | На что смотреть |
| --- | --- | --- |
| Общий throughput | `Total Incoming RPS` | Общая интенсивность запросов, входящих через Nginx, рассчитанная через `rate(...[5m])`. |
| Throughput по endpoint | `Endpoints requests RPS` | Распределение RPS по API endpoint. |
| Gateway и приложение | `Gateway RPS vs Symfony RPS` | Доходит ли наблюдаемый на Gateway трафик до Symfony с сопоставимой интенсивностью. |
| Ошибки | `Errors API Gateway` | Доля внешних HTTP-ответов 4xx/5xx по скользящему окну 5 минут; gauge показывает последнее доступное значение. |
| Latency | `Latency P50 / P95 / P99`, `Latency By Endpoint` | Перцентили из гистограмм приложения и p95 по endpoint за 5 минут, а не клиентская latency k6. |
| Ёмкость PHP-FPM | `web php fpm workers` | Active, idle и total processes, а также `listen_queue` по каждому web-сервису. |
| Инфраструктура | Панели CPU, system load, memory, swap, disk, filesystem, network и PostgreSQL | Нагрузка на ресурсы в сопоставлении с throughput и latency. |

На стабильном участке снимка latency приложения составляет ориентировочно **p50 ≈ 20 мс, p95 ≈ 45 мс и p99 ≈ 60–65 мс**. Это визуальные оценки по толщине отдельных областей stacked-графика, а не точные экспортированные измерения или клиентская latency k6. В обеих latency-панелях включено накопление серий: высота верхней границы показывает сумму, а не отдельный перцентиль. Значения отдельных серий следует смотреть во всплывающей подсказке живого дашборда.

В PHP-FPM-панели `listen_queue` показывает число запросов, ожидающих свободного worker. Рост очереди при отсутствии idle processes указывает на насыщение пула. Нулевые значения означают, что очередь не наблюдалась в моменты сбора метрик; краткие очереди между измерениями возможны.

Оптимизации соединений включают persistent PDO-подключения к PostgreSQL в `prod` у Symfony, Catalog и Cart, persistent Redis-подключения для прикладных кешей и метрик, а также FastCGI keepalive между Nginx и PHP-FPM. Интегрированный Elasticsearch-клиент использует `curl_share_init_persistent()` из PHP 8.5 для сохранения пула cURL-соединений и DNS-кеша между запросами в пределах worker-процесса. Эти настройки сокращают повторное установление соединений; отдельный прирост от каждой оптимизации не измерен. [Подробности реализации](symfony/docs/mr-task-10-ru.md#2026-09-24--persistent-connections-и-оценка-latency).

#### Elasticsearch: реализация и измеренные результаты

В Task 10 реализован переключаемый Elasticsearch reader каталога (поиск, фильтрация, сортировка, пагинация и точный подсчёт), при этом источником истины остаётся PostgreSQL. Изменения попадают в индекс через transactional outbox и RabbitMQ. [Подтверждённый full reindex](catalog-service/docs/elasticsearch-reindex.md#подтверждённый-результат) обработал **1 000 000 товаров за 00:09:18** со скоростью около **1 792 документов/с**, **без ошибок индексации** и с успешным переключением alias. Это скорость индексации, а не HTTP RPS.

Измеренный прогресс приложения: **525,54 запроса/с** в mixed-load прогоне k6 для Task 9 и более поздний стабильный baseline около **1 750 запросов/с**, показанный выше. Это не контролируемое сравнение PostgreSQL с Elasticsearch: поздний результат включает несколько изменений приложения и инфраструктуры, а сохранённые материалы не подтверждают, какая read-модель каталога использовалась в этом прогоне. Поэтому численный прирост RPS нельзя приписывать именно Elasticsearch. [Фактический результат Task 10](symfony/docs/mr-task-10-ru.md#2026-09-24--реализация-elasticsearch-и-измеренные-результаты).

#### Результат производительности Task 9

[Подробные заметки о производительности Task 9](symfony/docs/task-9.md) описывают предыдущий цикл оптимизации и его тестовое окружение.

Замер Task 8 около **80 RPS** сохранён как исходный ориентир. Он был получен на ноутбуке Intel Core i5 с 8 ГБ RAM, где API, базы данных, мониторинг и k6 одновременно работали на одном WSL-хосте. Подробные baseline-перцентили не были зафиксированы, поэтому это значение нельзя считать контролируемым before/after benchmark.

Итоговый mixed-load запуск Task 9 выполнялся в отдельном профиле `load_test` на Intel Core i9 с 64 ГБ RAM и каталогом примерно в 1 млн товаров. В течение примерно пяти минут использовалось 300 виртуальных пользователей (225 browsing, 60 shopping и 15 checkout). k6 завершил 29 001 итерацию и выполнил 159 646 HTTP-запросов со средней скоростью **525,54 запроса/с** и **0,00% HTTP-ошибок**. Средняя latency составила **202,80 мс**, медиана — **169,55 мс**, p90 — **273,56 мс**, p95 — **307,64 мс**. В верхней части прогона Grafana зафиксировала примерно **643–678 gateway RPS**.

График latency нужно интерпретировать по endpoint: запросы каталога выполнялись примерно за **200 мс**, а значение около **2 секунд** относится к авторизации и не является latency каталога.

![Результат mixed-load теста k6 для Task 9](docs/images/k6-results.png)

![RPS и CPU в Grafana для Task 9](docs/images/rps-results.png)

![Ошибки и latency в Grafana для Task 9](docs/images/grafana-latency.png)

В рамках задачи добавлены общий multi-stage PHP build с отдельными production-, development- и load-test-targets; OPcache для production и Xdebug для development; отдельные Redis-инстансы прикладного кеша, изолированные от Redis-хранилища метрик; production-like load-test окружение; инструменты сопоставления profiler- и SQL-данных; а также опциональный look-ahead режим пагинации каталога, который загружает `limit + 1` строку и возвращает `hasNextPage`, не выполняя точный подсчёт общего количества. Для повторяемого тестирования также согласованы environment-, restart-, cache-reset-, fixtures-, CORS/CSRF-, Swagger- и diagnostic-скрипты.

Эксперименты показали, что настройка runtime и изоляция кешей убирают лишние application overhead, а отказ от точного `COUNT` заметно облегчает основной путь списка каталога. Главным оставшимся bottleneck каталога является работа PostgreSQL с тяжёлыми запросами `COUNT`, фильтрацией и агрегациями. Дальнейшая оптимизация будет отдельной задачей по созданию специализированной read-модели/search engine каталога на Elasticsearch. Elasticsearch намеренно не реализуется в рамках Task 9.

Эти показатели отражают достигнутую производительность на итоговом компьютере, но не являются строгим коэффициентом ускорения относительно Task 8 из-за разного оборудования и состава исходных метрик. Приложение и генератор нагрузки по-прежнему работали на одном хосте, авторизация осталась самой медленной наблюдаемой группой endpoint, CPU приближался к насыщению на высокой нагрузке, а точные totals и сложные filtered/aggregated запросы каталога всё ещё могут быть тяжёлыми для PostgreSQL.

### Мониторинг Kubernetes

В Kubernetes dashboard можно выбрать Auth, Catalog, Cart или **All**. Метрики PHP-FPM привязаны к отдельным Pod при изменении числа реплик, а application metrics из общего Redis собираются один раз на сервис. Объединённый dashboard показывает в одном месте трафик приложения, ошибки и задержку gateway, инфраструктуру, PostgreSQL, состояние Pod, CPU и память:

![Объединённый dashboard Grafana Kubernetes: приложение, инфраструктура, база данных, Pod, CPU и память](<docs/images/Symfony services _ Kubernetes _ Combined-1791129935393.png>)

В Task 11 настроены независимые HPA для Auth, Catalog и Cart по очереди PHP-FPM каждого Pod через Prometheus Adapter. Текущая цель Helm — 10 ожидающих запросов на Pod при границах 1–20 реплик на сервис. На снимке Grafana видны два нагрузочных интервала, рост очередей и числа ready HTTP Pod, Gateway RPS, latency и ресурсы. Пик визуально близок к 1400 RPS; это другое временное окно, чем снимок Kibana ниже, и не итоговый средний RPS k6. Снимок не устанавливает причину каждого изменения числа Pod. [Конфигурация HPA](kubernetes/README.md#%D0%B3%D0%BE%D1%80%D0%B8%D0%B7%D0%BE%D0%BD%D1%82%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B5-%D0%BC%D0%B0%D1%81%D1%88%D1%82%D0%B0%D0%B1%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-http-%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2) и [наблюдения Task 11](symfony/docs/task-11.md#%D1%80%D0%B5%D0%B0%D0%BB%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B9-hpa-%D0%B8-%D0%BD%D0%B0%D0%B1%D0%BB%D1%8E%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BF%D0%BE%D0%B4-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%BE%D0%B9) содержат детали.

![Task 11: Grafana, RPS, latency, PHP-FPM, Pod и ресурсы](<symfony/docs/images/11 task Symfony services _ Kubernetes _ Combined-1793541598970.png>)

В Task 11 также реализован централизованный анализ HTTP-логов Kubernetes `prod`/`load-test`: Nginx → Filebeat → отдельный Elasticsearch Logs → Kibana Logs. Созданный дашборд Kibana за **1 ноября 2026 года, 18:31–18:44** содержит четыре графика: access-записи Gateway/с, распределение latency, максимум длительности по источникам и частоты отдельных кодов 2xx/4xx/5xx. На значительной части интервала наблюдается около **1400 записей Gateway/с**. Фильтры по времени, статусу, сервису и `request_id` позволяют исследовать отдельные ошибки и медленные запросы рядом с изменениями RPS. Это наблюдение по логам, а не доказанный максимум приложения. [Дашборд и практический анализ](symfony/docs/task-11.md#%D1%86%D0%B5%D0%BD%D1%82%D1%80%D0%B0%D0%BB%D0%B8%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-http-%D0%BB%D0%BE%D0%B3%D0%B8-%D0%B8-%D0%B4%D0%B0%D1%88%D0%B1%D0%BE%D1%80%D0%B4-kibana) и [настройка логов](kubernetes/README.md#%D0%BB%D0%BE%D0%B3%D0%B8-%D0%B7%D0%B0%D0%BF%D1%80%D0%BE%D1%81%D0%BE%D0%B2-nginx) содержат детали.

В более позднем интервале **4 ноября 2026 года**, после увеличения исходного лимита Go-прокси `maxConnections = 32` и числа VU в k6, Gateway-логи показывают примерно **1300–1500 завершённых запросов/с** с отдельными более высокими пиками. Дополнительные наблюдения указывают на рост задержек и плато пропускной способности при повышении конкурентной нагрузки. Значение около **4000** на гистограмме latency — число записей в интервале длительности, а не RPS или количество одновременных запросов. Ограничивающий компонент и отдельный эффект изменения лимита не установлены; для дальнейшего роста производительности требуется отдельное исследование. [Дополнительный прогон и границы выводов](symfony/docs/task-11.md#%D0%B4%D0%BE%D0%BF%D0%BE%D0%BB%D0%BD%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D0%BF%D1%80%D0%BE%D0%B3%D0%BE%D0%BD-%D1%81-%D0%BF%D0%BE%D0%B2%D1%8B%D1%88%D0%B5%D0%BD%D0%BD%D0%BE%D0%B9-%D0%BA%D0%BE%D0%BD%D0%BA%D1%83%D1%80%D0%B5%D0%BD%D1%82%D0%BD%D0%BE%D0%B9-%D0%BD%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BA%D0%BE%D0%B9).

![Task 11: Kibana, RPS по HTTP-логам, задержки и статусы](<symfony/docs/images/11 task kuber RPS.png>)

Ниже крупнее показаны новые графики ресурсов:

![Grafana Kubernetes: Top 15 Pod по CPU и память относительно лимита по сервису и Pod](<docs/images/new grafana charts.png>)

На скриншоте показан CPU-график с выбором Top 15. Сейчас панель **CPU by Pod** по умолчанию использует **CPU Pod limit = All** и суммирует все подходящие Pod с метками в выбранных namespace; значение **15** возвращает вид Top 15. Ни один режим не показывает общую нагрузку CPU всего кластера. График памяти по сервису сравнивает суммарное использование памяти с суммой лимитов этого сервиса. График по Pod показывает отдельные Pod во всех namespace и помогает найти реплику или системный Pod, приближающийся к лимиту.

![Grafana Kubernetes: память относительно лимита по сервису и контейнеру](<docs/images/new grafana charts2.png>)

График по паре service/container показывает отдельно, например, `catalog / nginx` и `catalog / php`, объединяя реплики каждого типа контейнера. Процент равен сумме используемой памяти, делённой на сумму положительных лимитов памяти соответствующих контейнеров. Контейнеры без положительного лимита в расчёт не входят.

| Вопрос во время демонстрации или k6-теста | Что открыть | Какое решение принять |
|---|---|---|
| Какой Pod расходует больше всего CPU? Отличается ли одна реплика? | **CPU by Pod** по выбранным namespace (**CPU Pod limit** по умолчанию **All**, либо выберите **15**), затем **CPU cores by Pod** нужного сервиса. | Равномерно ли распределена нагрузка между репликами. CPU измеряется в ядрах; stacked-сумма не равна CPU всего кластера. |
| Близок ли сервис или отдельный контейнер к лимиту памяти? | **Memory usage / limit by service**, затем **by service and container**, затем **by Pod**. | Давление есть у всех реплик или только у одного типа контейнера либо Pod. Серии `catalog / php` и `catalog / nginx` остаются раздельными. |
| Подходят ли настройки ресурсов и работает ли горизонтальное масштабирование под нагрузкой? | Сравнить ядра CPU и проценты памяти с requests/limits в манифестах; смотреть **HTTP Pods: running / ready**, **Pod lifecycle** и PHP-FPM queue. | Подобрать ресурсы по замерам, затем проверить, что HPA добавляет готовые реплики и они делят трафик. Панелей отношения CPU к request/limit сейчас нет. |

Начните с симптома на уровне сервиса, уточните тип контейнера и найдите выбивающуюся реплику на графике по Pod; точные значения смотрите в tooltip Grafana. [Инструкция по мониторингу Kubernetes](kubernetes/README.md#%D0%BC%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3) описывает запросы, уровни агрегации и сценарий k6/HPA.

#### Производительность и ресурсы Kubernetes

- [Бенчмарк производительности сервера](docs/performance/hardware-benchmark.md) — характеристики машины, процедура тестирования и результаты Sysbench/FIO.
- [Калибровка ресурсов Kubernetes](docs/performance/kubernetes-resource-calibration.md) — наблюдаемое потребление CPU под нагрузкой и соответствующие `requests`/`limits` Helm.
- [Результаты нагрузочного тестирования и мониторинга Task 11](symfony/docs/task-11.md) — измерения, ограничения и следующий этап исследования.

## Ход разработки

### Задачи

#### `Task 1`: Запуск Swagger-документации и подготовка базового News API - done
- Brief info: Запустить Swagger/OpenAPI-документацию и подготовить первые versioned endpoints News API.
- Файл задачи: [symfony/docs/task-1.md](symfony/docs/task-1.md)
- Merge Request 1: <https://github.com/ivanserg0692/symfony2026/pull/1>
#### `Task 2`: Добавление JWT-аутентификации и ручек авторизации - done
- Brief info: Добавить JWT login, refresh, current-user endpoints, cookie support, rate limiting и защиту приватных маршрутов.
-  Merge Request 2: <https://github.com/ivanserg0692/symfony2026/pull/2>
- Файл задачи: [symfony/docs/task-2.md](symfony/docs/task-2.md)
- Результат MR: [symfony/docs/mr-task-2.md](symfony/docs/mr-task-2.md)
#### `Task 3`: Добавление проверки доступа к News API - done
- Brief info: Разделить публичные и защищенные маршруты News API через роли и корректные ошибки авторизации.
- Merge Request 3: <https://github.com/ivanserg0692/symfony2026/pull/3>
- Файл задачи: [symfony/docs/task-3.md](symfony/docs/task-3.md)
- Результат MR (EN): [symfony/docs/mr-task-3-en.md](symfony/docs/mr-task-3-en.md)
- Результат MR (RU): [symfony/docs/mr-task-3-ru.md](symfony/docs/mr-task-3-ru.md)
#### `Task 4`: Добавление уведомлений через email и внутренние notifications - done
- Brief info: Добавить внутренние уведомления пользователей, email-канал, notification endpoints и уведомления о модерации.
- Merge Request 4: <https://github.com/ivanserg0692/symfony2026/pull/4>
- Файл задачи: [symfony/docs/task-4.md](symfony/docs/task-4.md)
- Результат MR (EN): [symfony/docs/mr-task-4-en.md](symfony/docs/mr-task-4-en.md)
- Результат MR (RU): [symfony/docs/mr-task-4-ru.md](symfony/docs/mr-task-4-ru.md)
#### `Task 5`: Экспорт новостей в S3 через очередь - done
- Brief info: Реализовать асинхронный экспорт новостей через Symfony Messenger, RabbitMQ и MinIO/S3-compatible storage.
- Merge Request 5: <https://github.com/ivanserg0692/symfony2026/pull/5>
- Файл задачи: [symfony/docs/task-5.md](symfony/docs/task-5.md)
- Результат MR (EN): [symfony/docs/mr-task-5-en.md](symfony/docs/mr-task-5-en.md)
- Результат MR (RU): [symfony/docs/mr-task-5-ru.md](symfony/docs/mr-task-5-ru.md)
#### `Task 6`: Frontend-приложение на refine для существующего API - done
- Brief info: Создать отдельный React/Next.js/refine frontend, который работает с существующим Symfony `/api/v1` HTTP API.
- Backend Merge Request 6: <https://github.com/ivanserg0692/symfony2026/pull/6>
- Frontend Merge Request 6: <https://github.com/ivanserg0692/symfony2026-frontend/pull/1>
- Файл задачи: [symfony/docs/task-6.md](symfony/docs/task-6.md)
- Результат MR (EN): [symfony/docs/mr-task-6-en.md](symfony/docs/mr-task-6-en.md)
- Результат MR (RU): [symfony/docs/mr-task-6-ru.md](symfony/docs/mr-task-6-ru.md)
#### `Task 7`: Архитектура backend-сервисов с nginx API Gateway, основным Symfony-сервисом и внутренним gRPC - completed
- Brief info: Зафиксировать и завершить backend-архитектуру с nginx как REST gateway и gRPC только для внутренних service-to-service вызовов.
- Backend Merge Request 7: <https://github.com/ivanserg0692/symfony2026/pull/7>
- Frontend Merge Request 7: TBD
- Файл задачи: [symfony/docs/task-7.md](symfony/docs/task-7.md)
- Результат MR (EN): [symfony/docs/mr-task-7-en.md](symfony/docs/mr-task-7-en.md)
- Результат MR (RU): [symfony/docs/mr-task-7-ru.md](symfony/docs/mr-task-7-ru.md)
##### `Task 7.1`: Разработка backend-сервисов Catalog Service и Order/Cart Service - completed
- Brief info: Вынести каталог и корзину/заказы в отдельные backend-сервисы с REST endpoints и внутренними gRPC-контрактами.
- Backend Merge Request 7.1: <https://github.com/ivanserg0692/symfony2026/pull/9>
- Frontend Merge Request 7.1: TBD
- Файл задачи: [symfony/docs/task-7-1.md](symfony/docs/task-7-1.md)
- Результат MR (EN): [symfony/docs/mr-task-7-1-en.md](symfony/docs/mr-task-7-1-en.md)
- Результат MR (RU): [symfony/docs/mr-task-7-1-ru.md](symfony/docs/mr-task-7-1-ru.md)
##### `Task 7.2`: Доработка Cart/Order endpoints, которым нужны gRPC-интеграции - completed
- Brief info: Доработать Cart/Order сценарии, которым нужны проверки Catalog Service через gRPC и product snapshots.
- Backend Merge Request 7.2: <https://github.com/ivanserg0692/symfony2026/pull/10>
- Frontend Merge Request 7.2: TBD
- Файл задачи: [symfony/docs/task-7.2.md](symfony/docs/task-7.2.md)
- Результат MR (EN): [symfony/docs/mr-task-7.2-en.md](symfony/docs/mr-task-7.2-en.md)
- Результат MR (RU): [symfony/docs/mr-task-7.2-ru.md](symfony/docs/mr-task-7.2-ru.md)
- gRPC-контракты: [grpc-contracts/README.md](grpc-contracts/README.md)
- Документация тестирования: [TESTING.md](TESTING.md)
- Диаграмма order snapshot flow: [symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png](symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png)
##### `Task 7.3`: Реализация внешнего API Gateway для публичного REST/HTTP контракта - completed
- Brief info: Реализовать nginx API Gateway как единственную внешнюю REST/HTTP точку входа и оставить OpenAPI endpoints сервисов внутренними.
- Backend Merge Request 7.3: https://github.com/ivanserg0692/symfony2026/pull/11
- Frontend Merge Request 7.3: TBD
- Файл задачи: [symfony/docs/task-7.3.md](symfony/docs/task-7.3.md)
- Результат MR (EN): [symfony/docs/mr-task-7.3-en.md](symfony/docs/mr-task-7.3-en.md)
- Результат MR (RU): [symfony/docs/mr-task-7.3-ru.md](symfony/docs/mr-task-7.3-ru.md)

#### `Task 8`: Мониторинг и нагрузочное тестирование интернет-магазина - completed
- Brief info: Реализовать мониторинг application, gateway, database, gRPC и system metrics через Prometheus и Grafana, а также нагрузочные сценарии k6.
- Backend Merge Request 8: <https://github.com/ivanserg0692/symfony2026/pull/12>
- Frontend Merge Request 8: TBD
- Файл задачи: [symfony/docs/task-8.md](symfony/docs/task-8.md)
- Результат MR (EN): [symfony/docs/mr-task-8-en.md](symfony/docs/mr-task-8-en.md)
- Результат MR (RU): [symfony/docs/mr-task-8-ru.md](symfony/docs/mr-task-8-ru.md)

#### `Task 9`: Оптимизация производительности приложения, повышение RPS и настройка PHP-окружения - completed
- Brief info: В итоговом mixed-load тесте достигнуто в среднем 525,54 запроса/с при 0,00% HTTP-ошибок; главным оставшимся bottleneck каталога признаны тяжёлые PostgreSQL `COUNT`, фильтрация и агрегации, а Elasticsearch read model вынесена в отдельную задачу.
- Backend Merge Request 9: <https://github.com/ivanserg0692/symfony2026/pull/13>
- Frontend Merge Request 9: TBD
- Файл задачи: [symfony/docs/task-9.md](symfony/docs/task-9.md)
- Результат MR (EN): [symfony/docs/mr-task-9-en.md](symfony/docs/mr-task-9-en.md)
- Результат MR (RU): [symfony/docs/mr-task-9-ru.md](symfony/docs/mr-task-9-ru.md)

#### `Task 10`: Elasticsearch read-модель каталога для поиска, фильтрации, агрегаций и пресетов - done
- Brief info: Реализованы full и incremental indexing, переключаемый Elasticsearch reader каталога и мониторинг нагрузочного теста. В отслеживаемом `.env` выбран Elasticsearch; fallback конфигурации — Doctrine. Фасеты, пресеты и запланированное контролируемое сравнение с PostgreSQL не зафиксированы как завершённые.
- Backend Merge Request 10: <https://github.com/ivanserg0692/symfony2026/pull/14>
- Frontend Merge Request 10: TBD
- Файл задачи: [symfony/docs/task-10.md](symfony/docs/task-10.md)
- Результат MR (EN): [symfony/docs/mr-task-10-en.md](symfony/docs/mr-task-10-en.md)
- Результат MR (RU): [symfony/docs/mr-task-10-ru.md](symfony/docs/mr-task-10-ru.md)
- Runbook полной переиндексации каталога: [catalog-service/docs/elasticsearch-reindex.md](catalog-service/docs/elasticsearch-reindex.md)

#### `Task 11`: Нагрузочное тестирование и мониторинг Kubernetes — документирование завершено
- Brief info: В Task 11 реализованы HPA для Auth, Catalog и Cart по очереди PHP-FPM и централизованный сбор HTTP-логов через Filebeat, отдельный Elasticsearch Logs и Kibana. После увеличения исходного лимита TCP-соединений Go-прокси с 32 и числа VU в k6 в более позднем интервале наблюдались около 1500 завершённых запросов Gateway/с и признаки насыщения с ростом задержек. Вклад изменения лимита и количественный эффект HPA не подтверждены отдельно. [Итоговый отчёт](symfony/docs/task-11.md).
- Backend Merge Request 11: <https://github.com/ivanserg0692/symfony2026/pull/15>
- Файл задачи: [symfony/docs/task-11.md](symfony/docs/task-11.md)
- Результат MR (EN): [symfony/docs/mr-task-11-en.md](symfony/docs/mr-task-11-en.md)
- Результат MR (RU): [symfony/docs/mr-task-11-ru.md](symfony/docs/mr-task-11-ru.md)

#### `Task 12`: Разработка фронтенда интернет-магазина - done

- Brief info: В витрине доступны каталог с поиском, страницы товаров, гостевая и серверная корзины, оформление и история заказов. Витрина использует Symfony API и поддерживает светлую и тёмную темы. [Репозиторий фронтенда](https://github.com/ivanserg0692/symfony2026-frontend) · [Руководство по витрине](symfony/docs/storefront.md)
- Backend Merge Request 12: <https://github.com/ivanserg0692/symfony2026/pull/16>
- Frontend Merge Request 12: TBD
- Файл задачи: [symfony/docs/task-12.md](symfony/docs/task-12.md)
- Результат MR (EN): [symfony/docs/mr-task-12-en.md](symfony/docs/mr-task-12-en.md)
- Результат MR (RU): [symfony/docs/mr-task-12-ru.md](symfony/docs/mr-task-12-ru.md)

### История изменений

#### 2026-04-16

- Добавлен endpoint `GET /api/v1/news` со списком новостей, пагинацией и сортировкой
- Добавлен `ListQueryDto` для маппинга query-параметров и описания схемы в Swagger
- Подключен `Pagerfanta` для пагинированного ответа списка News
- Обновлен запрос News: добавлен join автора и сериализация полей через группы `news:read` и `user:read`
- Расширена Swagger-документация для query-параметров и структуры ответа списка News
- Добавлен rate limit на `POST /api/v1/auth/login`

#### 2026-04-10

- Добавлена поддержка Swagger/OpenAPI для `api/v1`
- Текущий стек API-документации зафиксирован в этом README
- Добавлено описание задачи по запуску Swagger и подготовке базового News API
