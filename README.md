# 📘 Курс по MobX

Курс состоит из **13 уроков**. Они ведут от самых основ MobX до сборки полноценного приложения на твоём текущем стеке.

Каждый урок содержит: 🎯 цель, 📖 теорию, 💻 пример кода под твой стек и ✅ практическое задание.

---

## 🛠 Технологии

- React
- Vite
- TypeScript
- CSS Modules

---

## 🚀 Быстрый старт

### Установка зависимостей
```bash
npm install
```

### Запуск в режиме разработки
```bash
npm start
```

---

## 📑 Содержание (13 уроков)

| № | Урок | Что узнаешь |
|---|------|-------------|
| 1 | Введение и установка | Что такое MobX, зачем он нужен, как подключить к Vite-проекту |
| 2 |👉 Observable | Наблюдаемое состояние |
| 3 | Actions | Правильное изменение состояния |
| 4 | Computed | Вычисляемые значения |
| 5 | Reactions | autorun, reaction, when |
| 6 | observer() | Интеграция MobX с React-компонентами |
| 7 | Store + Context | Архитектура нескольких сторов |
| 8 | MobX + TypeScript | makeAutoObservable vs makeObservable, типизация |
| 9 | Асинхронность | runInAction, flow, работа с API |
| 10 | Коллекции | observable.array / map / set |
| 11 | MobX + CSS Modules | Динамические классы на основе состояния |
| 12 | Оптимизация | Лучшие практики и частые ошибки |
| 13 | Итоговый проект | Todo-приложение со всем пройденным |

---

## Урок 2: Observable — наблюдаемое состояние

### 🎯 Цель
Создать первый стор с наблюдаемым полем.

### 📖 Теория
`makeAutoObservable(this)` в конструкторе класса автоматически превращает:
- поля → в `observable`,
- методы → в `action`,
- геттеры (`get`) → в `computed`.

Это самый удобный способ для TypeScript-проектов: не нужно вручную аннотировать каждое поле.

### 💻 Пример
```ts
// src/stores/counterStore.ts
import { makeAutoObservable } from "mobx";

class CounterStore {
  count = 0;

  constructor() {
    makeAutoObservable(this);
  }
}

export const counterStore = new CounterStore();
```

### ✅ Практика
Добавь в `CounterStore` ещё одно observable-поле, например `step = 1`.
