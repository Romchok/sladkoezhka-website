# 🚀 Размещение проекта на GitHub

## 📋 Пошаговая инструкция

### 1. Создание репозитория на GitHub
1. Перейдите на [github.com](https://github.com)
2. Нажмите кнопку **"New repository"** (зеленая кнопка)
3. Введите название репозитория: `bakery-sladkoezhka` или `sladkoezhka-website`
4. Добавьте описание: `Теплый и привлекательный сайт для пекарни "Сладкоежка"`
5. Выберите **Public** (публичный)
6. **НЕ** ставьте галочки на "Add a README file", "Add .gitignore", "Choose a license"
7. Нажмите **"Create repository"**

### 2. Подключение локального репозитория к GitHub
```bash
# Добавьте удаленный репозиторий (замените YOUR_USERNAME на ваше имя пользователя)
git remote add origin https://github.com/YOUR_USERNAME/bakery-sladkoezhka.git

# Переименуйте основную ветку в main (если нужно)
git branch -M main

# Отправьте код на GitHub
git push -u origin main
```

### 3. Альтернативный способ (если репозиторий уже создан)
```bash
# Клонируйте существующий репозиторий
git clone https://github.com/YOUR_USERNAME/bakery-sladkoezhka.git

# Скопируйте все файлы проекта в папку
# Затем выполните:
git add .
git commit -m "Add bakery website files"
git push
```

## 🔧 Настройка GitHub Pages (опционально)

### Включение GitHub Pages:
1. Перейдите в **Settings** вашего репозитория
2. В левом меню найдите **Pages**
3. В разделе **Source** выберите **Deploy from a branch**
4. Выберите ветку **main** и папку **/(root)**
5. Нажмите **Save**

### Ваш сайт будет доступен по адресу:
```
https://YOUR_USERNAME.github.io/bakery-sladkoezhka/
```

## 📁 Структура проекта на GitHub

```
bakery-sladkoezhka/
├── index.html          # Главная страница
├── styles.css          # Стили
├── script.js           # JavaScript функционал
├── README.md           # Описание проекта
├── .gitignore          # Исключения для Git
└── GITHUB_SETUP.md     # Эта инструкция
```

## ⚠️ Важные моменты

- ✅ **Все файлы готовы** к загрузке на GitHub
- ✅ **Личные данные удалены** из кода
- ✅ **Демонстрационные контакты** можно заменить на реальные
- ✅ **Проект полностью функционален** и готов к использованию

## 🎯 После загрузки на GitHub

1. **Обновите README.md** - замените демонстрационные данные на реальные
2. **Настройте GitHub Pages** для демонстрации сайта
3. **Добавьте описание** в профиль репозитория
4. **Поделитесь ссылкой** с клиентами или в портфолио

---

**Удачи с размещением проекта! 🎉**
