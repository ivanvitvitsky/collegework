# Вариант 4

## 1. Проверка высказывания при \(X=4\)

\[
(X>4)\lor\overline{(X>1)}\lor(X>4).
\]

При \(X=4\): \(4>4\) — ложь, а \(4>1\) — истина. Поэтому

\[
0\lor\overline{1}\lor0=0.
\]

**Ответ: ложь.**

## 2. Прямая и пересекающиеся плоскости

**Высказывание истинно.** Направление прямой, параллельной плоскости, лежит в направлении этой плоскости. Если прямая параллельна обеим плоскостям, её направление принадлежит направлениям обеих. Для двух пересекающихся плоскостей общим направлением является направление их линии пересечения. Следовательно, исходная прямая параллельна линии пересечения плоскостей.

## 3. Логическое выражение и схема

\[
F_3=(\overline X\land(Y\lor Z))\lor((\overline X\to\overline Y)\lor Z).
\]

Заменим импликацию: \(\overline X\to\overline Y\equiv X\lor\overline Y\). Тогда

\[
\begin{aligned}
F_3&=(\overline X\land(Y\lor Z))\lor X\lor\overline Y\lor Z\\
   &\equiv X\lor Y\lor Z\lor\overline Y\\
   &\equiv 1.
\end{aligned}
\]

![Логическая схема](images/task-3-scheme.svg)

На изображении повторяющиеся входы с одинаковыми буквами обозначают одну и ту же переменную. Входы показаны в положении \(L=0\); на выходе получается \(F=H=1\). [Открыть схему в Falstad](https://falstad.com/circuit/circuitjs.html?ctz=DwYwlgTgBAZgvAIgIwKgFwM6IAwDpsEECsqYIiSuRBALAEw0DsRAHE0XUSVCAEaLVUAB34JBUAG4QBqALaYBAUwC0SFAD4AUFCjAAMlAAeiAJwA2KEkYWaLS9dTwE2YTgQB6LTv1HTFgMz+NnaBZo5uUEJuntq6BsYI5lA0SbbJ5uHOrlkx3gCSvsgmdPYWdCx2VmGwERgANjhUqAAWYDK5ugUJSMVQoVDlIUGZLlD1jdyt7V66APLQCf5sUBx2ttgr5SMeM8AAggB2ACaFRNZ9dBtmjCX+l9sdwPOn51VQ1yVV21AA9tOxTwWiGsQwsLDMND6wxqWV+-28zwS5g2-SQ2CIAWhTlGfzEOwBAHdCkk3j1Pg4YS5HkSkRZSeVSg9djSKAz6ZUkHQmYTCpyOSUiDRIWouZT8d4WWIhZZOStpUgzKNseLdJLBcLFStXoruRLCoNSgMMYyxdT9ca3pwAtgaLrVebrZCzo67cBJUlUb1Qq73Zi6QzvabmbyA0FLAyiJyfSG7JHbss49GEgb+gayUnEGnes7LMUM4kbCSGSlqsqzd1i0XY0L83y5ZClk6a0GebT0hYIe3852S+8nTqW3qEp2MRtGGHR-nxxZR1Bp30OFOw-4OHOzCFF4P7Ql1ptY7LVvm43uVrLA2Xgwlj-0c+fopfEB9DTcNl8t27Ci-n5cLkr763gR-O4x3XX9uxuX93gg-wbXA24bSgZE+lg99fRRBCkOA-NwQbMMWA9LF-yHRB8L9KBSIXUULwAhAKJXEpMM3ajvAAWV5dEyLUBC7xyLRgHccAIC0IA)

![Таблица истинности](images/task-3-truth-table.svg)

**Вывод:** выражение истинно при всех наборах значений переменных.

## 4. Логическое выражение

\[
F_4=\overline{(\overline A\land B)}\land\overline{(B\lor A)}.
\]

По законам де Моргана:

\[
\begin{aligned}
F_4&=(A\lor\overline B)\land(\overline B\land\overline A)\\
   &\equiv\overline A\land\overline B.
\end{aligned}
\]

![Таблица истинности](images/task-4-truth-table.svg)

**Ответ:** \(F_4=1\) только при \(A=0\) и \(B=0\).

## 5. Логическое выражение

\[
F_5=((\overline X\leftrightarrow\overline Y)\to(\overline Y\to\overline X))\lor(X\land\overline Y).
\]

В левой части импликация истинна: если \(\overline X\leftrightarrow\overline Y\) истинно, то значения \(\overline X\) и \(\overline Y\) равны, поэтому \(\overline Y\to\overline X\) истинно; если эквивалентность ложна, вся импликация также истинна. Значит, всё выражение истинно.

![Таблица истинности](images/task-5-truth-table.svg)

**Ответ:** \(F_5=1\) при всех наборах значений \(X\) и \(Y\).
