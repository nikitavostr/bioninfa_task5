# Сравнение структур, предсказанных AlphaFold2 и OmegaFold

**Востриков Никита Владимирович · Домашнее задание № 5 · Вариант 14**

Из 100 остатков MMLigner сопоставил **46 последовательных пар, с 42-го по 87-й остаток** в обеих моделях. На этом участке RMSD по атомам Cα равен **1,48 Å**. При том же наложении RMSD для всех 100 одноимённых остатков составляет **17,01 Å**. Таким образом, модели сходятся в геометрии центрального участка, а положение остальной части цепи предсказывают по-разному.

![Наложение структур в PyMOL. AlphaFold2 показан синим, OmegaFold оранжевым.](visualization/overview.png)

Синий — AlphaFold2, оранжевый — OmegaFold. [Вид сбоку](visualization/side.png) · [Интерактивная сессия PyMOL](visualization/variant14.pse)

## Исходные данные и расчёт

Оба ноутбука получили одну [последовательность в формате FASTA](sequence.fasta) из 100 аминокислот. Расчёты выполнены в Google Colab на CPU. Каждая модель содержит одну цепь A со всеми 100 остатками.

| Метод | Параметры выбранного предсказания | Ноутбук | Координаты |
| --- | --- | --- | --- |
| AlphaFold2 через ColabFold | Мономер, модель pTM № 1, seed 0, три рецикла, MSA из MMseqs2, без шаблонов и релаксации | [AlphaFold2.ipynb](notebooks/AlphaFold2.ipynb) | [AlphaFold2.pdb](structures/AlphaFold2.pdb) |
| OmegaFold | Одна цепь, четыре цикла, параметры release1 | [omegafold.ipynb](notebooks/omegafold.ipynb) | [OmegaFold.pdb](structures/OmegaFold.pdb) |

Для сравнения взято первое завершённое предсказание AlphaFold2, без отбора по близости к OmegaFold. Средние значения уверенности по полю B атомов Cα составили 86,83 для AlphaFold2 и 55,11 для OmegaFold. Эти оценки отражают уверенность соответствующих методов. Установить, какая модель точнее передаёт реальную структуру, по их взаимному наложению невозможно.

## Парное выравнивание

Ссылка «Try online» на [официальной странице MMLigner](https://lcb.infotech.monash.edu.au/mmligner/) возвращала HTTP 404. Использована официальная версия MMLigner 1.0.1 для macOS, контрольная сумма SHA-256 сверена с опубликованной авторами. Входные файлы содержат по одному мономеру. У обеих структур для выравнивания выбрана цепь A.

Из каталога `alignment` выполнена команда

```sh
mmligner ../structures/AlphaFold2.pdb:A ../structures/OmegaFold.pdb:A -o AlphaFold2_vs_OmegaFold --superpose
```

MMLigner нашёл одно значимое выравнивание. Покрытие 46 % означает, что низкое значение RMSD относится только к центральным 46 остаткам. Участки 1–41 и 88–100 в это выравнивание не вошли. Для дополнительной проверки по всей цепи взяты уже совмещённые координаты и рассчитан RMSD по 100 парам Cα с одинаковыми номерами, без повторного наложения.

| Полная выдача MMLigner | Содержимое |
| --- | --- |
| [Выравнивание в FASTA](alignment/AlphaFold2_vs_OmegaFold__1.afasta) | Соответствия и разрывы между цепями |
| [Статистика](alignment/AlphaFold2_vs_OmegaFold__1.stats) | Покрытие, RMSD и информационные оценки |
| [Совмещённые координаты OmegaFold](alignment/OmegaFold_superposed__1.pdb) | Модель в системе координат AlphaFold2 |
| [Журнал запуска](alignment/mmligner.log) | Полный терминальный вывод |

В сессию PyMOL загружены исходная структура AlphaFold2 и координаты OmegaFold после MMLigner. Для отображения цепь OmegaFold обозначена B. В исходных PDB обе цепи обозначены A. Сессия содержит два ракурса одного наложения.

Исходные ноутбуки курса — [ColabFold AlphaFold2](https://github.com/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb) и [OmegaFold](https://github.com/sokrypton/ColabFold/blob/main/beta/omegafold.ipynb).
