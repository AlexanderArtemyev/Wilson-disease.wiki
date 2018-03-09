Welcome to the Wilson-disease wiki!

## Структура проекта
1. Описание предметной области, задачи, целей: [README.md](https://github.com/AlexanderArtemyev/Wilson-disease/blob/master/README.md)
2. Первичная обработка и очистка данных: [preprocess_data.R](https://github.com/AlexanderArtemyev/Wilson-disease/blob/master/preprocess_data.R) (кодировка cp1251, исполнялся в RStudio / Windows); [preprocess_data.utf8.R](https://github.com/AlexanderArtemyev/Wilson-disease/blob/master/preprocess_data.utf8.R) (кодировка UTF-8).
3. Форматирование данных. Создание производных признаков: [preprocess_data.ipynb](https://github.com/AlexanderArtemyev/Wilson-disease/blob/master/preprocess_data.ipynb)
4. Первичное изучение данных: [explore_data.ipynb](https://github.com/AlexanderArtemyev/Wilson-disease/blob/master/explore_data.ipynb)
5. Оценка риска осложнений: линейная логистическая регрессия, ROC AUC. [Predict_LogisticRegression.ipynb](https://github.com/AlexanderArtemyev/Wilson-disease/blob/master/Predict_LogisticRegression.ipynb). Кластеризация. Выводы в конце.

## Что планируем делать

### Идеи
1. Self-Organising maps - СОММ Карты

### Ближайшее
1. KFold --> RepeatedKFold.
1. Классфикаторы. <br> Выявление важных групп признаков. 
    * Линейная логистическая регрессия (сделано),  <br> ElasticNet penalty: `sklearn.linear_model.SGDClassifier(loss='log', penalty='elasticnet', alpha=0.0001, l1_ratio=0.15)` https://github.com/scikit-learn/scikit-learn/issues/2968
    * Деревья: RandomForestClassifier, Yandex CatBoost.
1. Рефакторинг:
    * выделить общие для всего проекта объекты и функции -- в отдельные файлы -- и импортировать их [stackoverflow](https://stackoverflow.com/questions/21034373/how-to-load-edit-run-save-text-files-py-into-an-ipython-notebook-cell) -- **to do next** 
    * отделить первичную подготовку данных от исследований; 
    * структурировать исследования в виде независимых вычислительных "экспериментрв"; 
         * логирование результатов -- журнал экспериментов;
         * оформить повторяющиеся вычисления в виде функций.

### Сделано
1. Сделать расчёты в соответствии с логикой презентации данных.
1. Обсудить формат и структуру данных, содержание признаков. 
1. Обсудить результаты первичного изучения. Осудить аномалии, исправить в данных опечатки. 
    * Первичное изучение - explorative data analysis. <br> Обсудить возможные опечатки в данных.
1. Признаки
    1. Генетические признаки.
        * Попробовать шкалу 0, 1, 2 для всех признаков.
        * Масштабировать комбинированные признаки активности генов свертывающей и противосвертывающей систем.
    2. Попробовать один из признаков тяжести цирроза: 'Cirrhosis', 'ChildPugh', 'Advanced'. 
    3. Из признаков рост, вес, BMI оставить один: BMI.
    4. Снижение размерности модели путём исключения других сильно скоррелированных признаков - посмотреть.
1. Сравнить качество предсказания с генетическими признаками и без них. <br> Выяснить, насколько особенности генов (минорные аллели), регулирующих свёртывающую систему крови, <br> позволяют уточнить прогноз тяжести неврологических проявлений при болезни Вильсона-Коновалова (БВК).
1. Оценка доверительных интервалов: bootsrtap.

