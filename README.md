# Сравнение моделей AlphaFold2 и OmegaFold

Востриков Никита Владимирович · Домашнее задание № 5 · Вариант 14

В обоих ноутбуках задана одна [аминокислотная последовательность](sequence.fasta) длиной 100 остатков. Для парного структурного выравнивания назначен [MMLigner](https://lcb.infotech.monash.edu.au/mmligner/).

| Модель | Ноутбук с последовательностью варианта 14 |
| --- | --- |
| AlphaFold2 (ColabFold) | [Открыть в Colab](https://colab.research.google.com/github/nikitavostr/bioninfa_task5/blob/main/notebooks/AlphaFold2.ipynb) |
| OmegaFold | [Открыть в Colab](https://colab.research.google.com/github/nikitavostr/bioninfa_task5/blob/main/notebooks/omegafold.ipynb) |

Ноутбуки подготовлены на основе [AlphaFold2](https://github.com/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb) и [OmegaFold](https://github.com/sokrypton/ColabFold/blob/main/beta/omegafold.ipynb) из проекта ColabFold.

## Состояние работы

Подготовлены исходные данные и параметры расчётов. Для завершения работы нужны две предсказанные структуры PDB, выравнивание цепей A в MMLigner с полной выдачей, двухцветная визуализация, файл сессии и выводы по фактическим результатам.
