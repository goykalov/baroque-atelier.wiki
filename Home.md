# Barocco Atelier

Локальный генератор барочных залов для Rhino, Grasshopper и Windows. Он предлагает композиции внутри заданного объёма, строит ветвящуюся лепнину и сохраняет редактируемую геометрию и рецепт.

## Первый зал

1. [Скачайте текущую версию проекта](https://github.com/goykalov/baroque-atelier/archive/refs/heads/main.zip) и распакуйте архив.
2. В Rhino 9 откройте в Grasshopper файл **atelier/Atelier-Carved.gh**. Для отдельного Windows-приложения запустите **atelier/Start Atelier.cmd** с установленным Python 3.9+ и Tcl/Tk.
3. Выберите **Автономные правила** и нажмите **Найти новый зал**. Можно задать размеры и описать зал или оставить поле запроса пустым.
4. В режиме **Резной зал** попробуйте ползунок **Влияние формулы, %**. Он управляет вкладом ветвления и переплетения в рисунок лепнины.

[Инструкция по установке и локальной Qwen](https://github.com/goykalov/baroque-atelier/blob/main/docs/README.ru.md) · [English quickstart](https://github.com/goykalov/baroque-atelier#quickstart)

## Рецепты и правки

В Windows-приложении откройте JSON из галереи и нажмите **Пересобрать рецепт**. Храните вместе OBJ, MTL и используемые текстуры. Для локального редактирования выберите потолок или рельеф над дверью, введите запрос и нажмите **Применить правку**.

[Галерея и три рецепта резных залов](https://github.com/goykalov/baroque-atelier/blob/main/docs/SHOWCASE.md#carved-halls)

## Участие в проекте

[План развития](https://github.com/goykalov/baroque-atelier/blob/main/ROADMAP.md) · [Ближайший этап](https://github.com/goykalov/baroque-atelier/milestone/1) · [Задачи](https://github.com/goykalov/baroque-atelier/issues) · [Обсуждения](https://github.com/goykalov/baroque-atelier/discussions)

Для отчёта о проблеме приложите версию Rhino или Python, шаги, параметры и рецепт, если им можно поделиться. Для обсуждения композиции подойдут отмеченный скриншот, вид из Rhino и пояснение, какую часть зала стоит изменить.