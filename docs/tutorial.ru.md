---
layout: default
title: TechArt Tools — Туториал для новичков
---

<p>
<a href="{{ site.baseurl }}/">Guide</a> · <a href="{{ site.baseurl }}/tutorial.ru">Туториал</a> · <a href="{{ site.baseurl }}/checker-tutorial.ru">Checker</a>
<span style="float:right"><a href="{{ site.baseurl }}/tutorial">ENG</a> | <b style="background:#159957;color:#fff;padding:2px 10px;border-radius:4px">RU</b></span>
</p>

# Туториал для новичков: от сырой модели до проверенного ассета, готового к текстурированию

Мы проведём один меш (например, со стока или сгенерированный ИИ) через типичный процесс в TechArt Tools. Все шаги необязательны — берите нужное. Подробно про каждую кнопку — в [Guide]({{ site.baseurl }}/) (на английском).

## 0. Установка

1. Скачайте `techart_tools.zip` из [последнего релиза](https://github.com/Ivanou-Dzmitry/techart-tools/releases/latest).
2. В Blender 5.2+: **Edit → Preferences → Get Extensions** → меню справа сверху → **Install from Disk…** → выберите zip. Архив не распаковывайте.
3. Нажмите `N` в **3D Viewport** или **UV Editor** и откройте вкладку **TechArt Tools**. Все секции свёрнуты — раскрывайте только нужные.

**Сначала сохраните .blend.** Всё, что пишет файлы (экспорт, бейк, текстуры), кладёт их рядом с сохранённым .blend.

## 1. Подготовка меша (3D Viewport)

1. Выберите объект. **Preparation** → **Prepare Mesh**: показывает всё скрытое, применяет поворот и масштаб, добавляет материал, включает backface culling.
2. **Checker** → **Run Check**. Зелёное — всё в порядке, оранжевое/красное — нужно исправить. Если есть кнопка **Fix** — нажмите её.

![Панель 3D Viewport: Preparation, Statistics и результаты Checker]({{ site.baseurl }}/images/techarttools03.jpg)

## 2. Развёртка (UV Editor)

1. Войдите в **Edit Mode** и откройте **UV Editor**.
2. **UV Manipulation → Auto UV**: задайте **Margin** (для начала 0.03) и нажмите **Unwrap**. Cube-проекция и упаковка без поворотов, поэтому «верх» остаётся верхом. **Last run** показывает число шеллов.
3. Донастройка: **Rotate**, **Scale**, **Move UV**, **Flip**, **Align**. Изогнутую ленту из квадов выпрямит **Straighten**, растяжение уменьшит **Relax**.

## 3. Посмотреть UV на модели

1. Откройте **Checkers** и кликните по чекеру (обычно Standard). Растянутые или сжатые квадраты — признак плохих UV.
2. Выберите **Texture Size**, чтобы имитировать разрешение. Обновятся и модель, и UV Editor.
3. **Remove Checker** возвращает исходный материал.

![Панель UV Editor: UV Manipulation и Checkers]({{ site.baseurl }}/images/techarttools01.jpg)

## 4. Проверка texel density

1. Откройте **Texel**. **UV Utilization → Check** покажет, какая часть тайла 0–1 занята.
2. Выберите **Map size**, выделите несколько фейсов и нажмите **Get Texel**. Введите цель в **Desired texel (px/m)** и нажмите **Set Texel** — UV масштабируются под неё.
3. **Check Texel Density** красит фейсы: зелёный — в норме, розовый — растянут, синий — сжат.

![Панель Texel: Get, Set и Check Texel Density, с сообщением Tips]({{ site.baseurl }}/images/techarttools02.jpg)

## 5. Много одинаковых деталей? Сложите в стек

1. Ничего не выделяйте (весь меш) или выделите детали, затем **Stack Similar → To Stack**. Острова похожего размера накладываются друг на друга, результат раскладывается рядами.
2. Чтобы разделить стек на группы: выделите его, нажмите **Element Count**, задайте **Divide to**, затем **Divide**. Это помогает добавить разнообразия и убрать заметный тайлинг.

## 6. Текстуры (3D Viewport → Material)

- **Bake AO** — запекает ambient occlusion объекта на себя в `<имя>_ao.png`. Нужны UV.
- **Base Texture Set** — создаёт файлы `_am` (albedo), `_maor` (metal / AO / roughness) и `_nm` (плоская нормаль). Включите **Get Current Maps**, чтобы взять то, что уже есть в материале.
- **Gloss / Matte / NM** — быстрые материалы для оценки формы и нормалей.

## 7. Экспорт

**Tools → Export FBX** или **Export OBJ** пишет рядом с .blend. **Render Preview** — быстрая картинка, **Auto LOD** — LOD0–LOD3. В UV Editor **Tools → Export UV** сохраняет раскладку UV в PNG для рисования.

## Советы

- Панель **Tips** объясняет, что сделало последнее действие.
- Большинству UV-инструментов нужен Edit Mode; Checker и экспорт работают в Object Mode.
- Отмена (`Ctrl+Z`) работает для любого действия.
