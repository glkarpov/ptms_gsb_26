---
title: "Теория вероятностей и математическая статистика"
subtitle: "Проверка статистических гипотез II."
institute: "Программы БИ, УЦП, ТАДвБ ВШБ ВШЭ."
author: "Глеб Карпов"
format: 
    beamer:
        pdf-engine: xelatex
        aspectratio: 169
        fontsize: 9pt
        theme: Singapore
        fonmttheme: serif
        slide-level: 2
        section-titles: true
        incremental: true
        include-in-header: ../files/xeheader.tex  # Custom LaTeX commands and preamble
---

## Тестирование гипотез о разности долей признаков
### Схема постановки

\begin{center}
\begin{tikzpicture}[
  x=1cm, y=1cm, >=Stealth,
  processX/.style={circle, draw=blue!55!black, very thick, fill=blue!8,
                   minimum size=2.1cm, align=center, font=\small},
  processY/.style={circle, draw=teal!60!black, very thick, fill=teal!10,
                   minimum size=2.1cm, align=center, font=\small},
  sampleX/.style={draw=blue!45!black, thick, rounded corners=3pt, fill=blue!4,
                  minimum width=3.4cm, minimum height=1.05cm, align=center, font=\small},
  sampleY/.style={draw=teal!50!black, thick, rounded corners=3pt, fill=teal!5,
                  minimum width=3.4cm, minimum height=1.05cm, align=center, font=\small},
  interest/.style={align=center, font=\normalsize}
]
  % неизвестные процессы
  \node[processX] (X) at (0,2.4) {$X$\\[0.15em]{\footnotesize Bernoulli$(p_1)$}};
  \node[processY] (Y) at (8.2,2.4) {$Y$\\[0.15em]{\footnotesize Bernoulli$(p_2)$}};

  % что сравниваем
  \node[interest] (theta) at (4.1,2.4) {%
    интересует\\[0.2em]
    $\theta = p_1 - p_2$
  };
  \draw[gray!55, densely dashed] (X) -- (theta);
  \draw[gray!55, densely dashed] (theta) -- (Y);

  % выборки
  \node[sampleX] (sx) at (1.3,0) {$X_1,\ldots,X_n$};
  \node[sampleY] (sy) at (6.9,0) {$Y_1,\ldots,Y_m$};

  \draw[->, very thick, blue!55!black] (X.south) to[out=-70,in=110] (sx.north);
  \draw[->, very thick, teal!60!black] (Y.south) to[out=-110,in=70] (sy.north);

  \node[font=\footnotesize, gray!60!black] at (4.1,-0.85) {%
    наблюдаем только выборки; $p_1$, $p_2$ неизвестны
  };
\end{tikzpicture}
\end{center}

## Тестирование гипотез о разности долей бинарных признаков
### Начальные предположения

\begin{itemize}
    \item Две независимые выборки: $\mathcal{X} = \{X_1, \ldots, X_n\}$ из Бернулли с $P(X_i = 1) = p_1$, и $\mathcal{Y} = \{Y_1, \ldots, Y_m\}$ из Бернулли с $P(Y_i = 1) = p_2$.
    \item Если $n, m > 30$, то по ИТМЛ:
    $$
    \hat{p}_1 \sim \mathcal{N}\left(p_1, \frac{p_1(1-p_1)}{n}\right), \quad \hat{p}_2 \sim \mathcal{N}\left(p_2, \frac{p_2(1-p_2)}{m}\right)
    $$
\end{itemize}

## Тестирование гипотез о разности долей бинарных признаков
### Параметр $\theta$ и его оценка

\begin{itemize}
    \item Нас интересует разность истинных долей:
    $$
      \theta = p_1 - p_2
    $$
    \item Для неё существует несмещённая точечная оценка: $\hat{\theta} = \hat{p}_1 - \hat{p}_2$.
    \item Свойства:
    $$
    E[\hat{\theta}] = p_1 - p_2, \qquad Var[\hat{\theta}] = \frac{p_1(1-p_1)}{n} + \frac{p_2(1-p_2)}{m}
    $$
    \item Сумма нормальных — нормальная:
    $$
    \hat{\theta} \sim \mathcal{N}\left(p_1 - p_2, \frac{p_1(1-p_1)}{n} + \frac{p_2(1-p_2)}{m}\right)
    $$
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Пример 1: левосторонний тест

Фармацевтическая компания тестирует новое лекарство против стандартного лечения. Вопрос: выше ли доля выздоровления у нового лекарства?

\begin{itemize}
    \item Данные:
    \begin{itemize}
        \item Группа 1 (стандартное лечение): $n = 800$ пациентов, $\tilde{p}_1 = 0.65$
        \item Группа 2 (новое лекарство): $m = 400$ пациентов, $\tilde{p}_2 = 0.72$
    \end{itemize}
    \item Гипотезы:
    \begin{itemize}
        \item $H_0: p_1 = p_2$ (новое лекарство не более эффективно)
        \item $H_1: p_1 < p_2$ (новое лекарство эффективнее)
    \end{itemize}
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Сведение к одной случайной величине

\begin{itemize}
    \item Сравниваем $p_1$ и $p_2$ через параметр $\theta = p_1 - p_2$ и его оценку $\hat{\theta} = \hat{p}_1 - \hat{p}_2$.
    \item Если $p_1 = p_2$, то $E[\hat{\theta}] = 0$; если $p_1 < p_2$, то $E[\hat{\theta}] < 0$.
    \item Значит тест о разности долей — это тест для $\theta$:
    $$
    H_0: \; \theta = 0, \qquad H_1: \; \theta < 0
    $$
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Левосторонний тест

Для тестирования $H_0: \theta = 0$ против $H_1: \theta < 0$ полагаем при $H_0$, что $p_1 = p_2 = p_c$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta} \sim \mathcal{N}\!\left(0,\; p_c(1-p_c)\left(\dfrac{1}{n}+\dfrac{1}{m}\right)\right)$}
    \end{equation*}
    \item Объединённая доля — оценка общей $p_c$ при $H_0$.
      Если в первой выборке $k$ успехов из $n$, во второй — $r$ из $m$, то
      $\tilde{p}_1 = k/n$, $\tilde{p}_2 = r/m$, и
    $$
    p_c = \frac{\tilde{p}_1 n + \tilde{p}_2 m}{n + m} = \frac{k + r}{n + m}.
    $$
    \item Общая идея: отклонять $H_0$, если реализация $\tilde{p}_1 - \tilde{p}_2$ достаточно мала, \textit{т.е.} $\tilde{p}_1 - \tilde{p}_2 < K$. Как выбрать $K$?
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Критическая область: откуда берётся формула

\begin{center}
{\Large
$
\displaystyle
P_{H_0}\left( \hat{\theta} < K \right) = \alpha
$
}
\end{center}

\vspace{1em}
Идея та же, что и раньше: калибруем границу $K$ так, чтобы вероятность ложного отклонения при верной $H_0$ равнялась $\alpha$.


## Тестирование гипотез о разности долей двух бинарных признаков
### Левосторонний тест

\begin{itemize}
    \item Преобразование к стандартному нормальному:
    $$
    P_{H_0}(\hat{\theta} < K)
    = P_{H_0}\!\left(
    \colorbox{red!20}{$\dfrac{\hat{\theta}}{\sqrt{p_c(1-p_c)\left(\frac{1}{n}+\frac{1}{m}\right)}}$}
    <
    \colorbox{green!20}{$\dfrac{K}{\sqrt{p_c(1-p_c)\left(\frac{1}{n}+\frac{1}{m}\right)}}$}
    \right)
    = P\!\left(\colorbox{red!20}{$Z$} < \colorbox{green!20}{$-z_{\alpha}$}\right)
    $$
    \item Граница в исходных единицах:
    $$
    \colorbox{green!20}{$K$} = -\,z_{\alpha}\sqrt{p_c(1-p_c)\left(\dfrac{1}{n}+\dfrac{1}{m}\right)}
    $$
    или через score:
    $$
    z_{\text{score}} = \frac{\tilde{p}_1 - \tilde{p}_2}{\sqrt{p_c(1-p_c)\left(\dfrac{1}{n}+\dfrac{1}{m}\right)}}
    $$
    \item Правило принятия решения: отклонить $H_0$, если $\tilde{p}_1 - \tilde{p}_2 < K$, или если $z_{\text{score}} < -z_{\alpha}$
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Пример 1: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: p_1 = p_2$ против $H_1: p_1 < p_2$ (левосторонний тест)
    \item \textbf{Данные}: $n = 800$, $m = 400$, $\tilde{p}_1 = 0.65$, $\tilde{p}_2 = 0.72$, $\alpha = 0.05$
    \item \textbf{Объединённая доля}: $k = 0.65\cdot 800 = 520$, $r = 0.72\cdot 400 = 288$,
    $$
    p_c = \frac{0.65\cdot 800 + 0.72\cdot 400}{800+400} = \frac{520+288}{1200} = 0.673
    $$
    \item \textbf{Критическая область}: $z_{0.05} = 1.645$
    $$
    K = -1.645\sqrt{0.673\cdot 0.327\cdot\left(\tfrac{1}{800}+\tfrac{1}{400}\right)} \approx -0.047
    $$
    \item \textbf{Решение}: $\tilde{p}_1 - \tilde{p}_2 = 0.65 - 0.72 = -0.07 < K \approx -0.047$, поэтому отклоняем $H_0$.
    \item \textbf{Через score}: $z_{\text{score}} \approx -2.58 < -1.645$, поэтому тоже отклоняем $H_0$.
    \item \textbf{Вывод}: Есть статистически значимые основания считать новое лекарство более эффективным, чем стандартное лечение.
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Пример 2: двусторонний тест

Сеть ресторанов сравнивает уровень удовлетворённости клиентов между двумя локациями.

\begin{itemize}
    \item Данные:
    \begin{itemize}
        \item Группа 1 (локация A): $n = 200$ клиентов, $\tilde{p}_1 = 0.85$
        \item Группа 2 (локация B): $m = 200$ клиентов, $\tilde{p}_2 = 0.78$
    \end{itemize}
    \item Гипотезы:
    \begin{itemize}
        \item $H_0: p_1 = p_2$ (нет разницы)
        \item $H_1: p_1 \neq p_2$ (уровни удовлетворённости различаются)
    \end{itemize}
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Двусторонний тест

Для тестирования $H_0: \theta = 0$ против $H_1: \theta \neq 0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta} \sim \mathcal{N}\!\left(0,\; p_c(1-p_c)\left(\dfrac{1}{n}+\dfrac{1}{m}\right)\right)$}
    \end{equation*}
    \item Объединённая доля: при $\tilde{p}_1 = k/n$, $\tilde{p}_2 = r/m$
    $$
    p_c = \frac{\tilde{p}_1 n + \tilde{p}_2 m}{n + m} = \frac{k + r}{n + m}.
    $$
    \item Общая идея: отклонять $H_0$, если разность $\tilde{p}_1 - \tilde{p}_2$ слишком велика по модулю.
\end{itemize}


## Тестирование гипотез о разности долей двух бинарных признаков
### Двусторонний тест через score

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta} \sim \mathcal{N}\!\left(0,\; p_c(1-p_c)\left(\dfrac{1}{n}+\dfrac{1}{m}\right)\right)$}
    \end{equation*}
    \item Score — стандартизация реализации:
    $$
    z_{\text{score}} = \frac{\tilde{p}_1 - \tilde{p}_2}{\sqrt{p_c(1-p_c)\left(\dfrac{1}{n}+\dfrac{1}{m}\right)}}
    $$
    \item Правило принятия решения: отклонить $H_0$, если $|z_{\text{score}}| > z_{\alpha/2}$.
\end{itemize}

## Тестирование гипотез о разности долей двух бинарных признаков
### Пример 2: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: p_1 = p_2$ против $H_1: p_1 \neq p_2$ (двусторонний тест)
    \item \textbf{Данные}: $n = m = 200$, $\tilde{p}_1 = 0.85$, $\tilde{p}_2 = 0.78$, $\alpha = 0.05$
    \item \textbf{Объединённая доля}: $k=170$, $r=156$, $p_c = \dfrac{170+156}{400} = 0.815$
    \item \textbf{Критическое значение}: $z_{0.025} = 1.96$
    \item \textbf{Score}: $|z_{\text{score}}| \approx 1.80 < 1.96$, поэтому не отклоняем $H_0$.
    \item \textbf{Вывод}: Нет достаточных оснований утверждать, что уровни удовлетворённости статистически значимо различаются.
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Схема постановки

\begin{center}
\begin{tikzpicture}[
  x=1cm, y=1cm, >=Stealth,
  processX/.style={circle, draw=blue!55!black, very thick, fill=blue!8,
                   minimum size=2.1cm, align=center, font=\small},
  processY/.style={circle, draw=teal!60!black, very thick, fill=teal!10,
                   minimum size=2.1cm, align=center, font=\small},
  sampleX/.style={draw=blue!45!black, thick, rounded corners=3pt, fill=blue!4,
                  minimum width=3.4cm, minimum height=1.05cm, align=center, font=\small},
  sampleY/.style={draw=teal!50!black, thick, rounded corners=3pt, fill=teal!5,
                  minimum width=3.4cm, minimum height=1.05cm, align=center, font=\small},
  interest/.style={align=center, font=\normalsize}
]
  % процессы
  \node[processX] (X) at (0,2.4) {$X$\\[0.15em]{\footnotesize $E[X]=\mu_1$}\\[-0.05em]{\footnotesize $Var[X]=\sigma_1^2$}};
  \node[processY] (Y) at (8.2,2.4) {$Y$\\[0.15em]{\footnotesize $E[Y]=\mu_2$}\\[-0.05em]{\footnotesize $Var[Y]=\sigma_2^2$}};

  % что сравниваем
  \node[interest] (theta) at (4.1,2.4) {%
    интересует\\[0.2em]
    $\theta = \mu_1 - \mu_2$
  };
  \draw[gray!55, densely dashed] (X) -- (theta);
  \draw[gray!55, densely dashed] (theta) -- (Y);

  % выборки
  \node[sampleX] (sx) at (1.3,0) {$X_1,\ldots,X_n$};
  \node[sampleY] (sy) at (6.9,0) {$Y_1,\ldots,Y_m$};

  \draw[->, very thick, blue!55!black] (X.south) to[out=-70,in=110] (sx.north);
  \draw[->, very thick, teal!60!black] (Y.south) to[out=-110,in=70] (sy.north);

  \node[font=\footnotesize, gray!60!black] at (4.1,-0.85) {%
    наблюдаем выборки; $\mu_1$, $\mu_2$ неизвестны, $\sigma_1^2$, $\sigma_2^2$ известны
  };
\end{tikzpicture}
\end{center}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Начальные предположения

\begin{itemize}
    \item Две независимые выборки: $\mathcal{X} = \{X_1, \ldots, X_n\}$, $\mathcal{Y} = \{Y_1, \ldots, Y_m\}$.
    \item Параметры: $\mu_1 \equiv E[X_i]$, $\sigma_1^2 \equiv Var[X_i]$, и $\mu_2 \equiv E[Y_i]$, $\sigma_2^2 \equiv Var[Y_i]$.
    \item Дисперсии $\sigma_1^2$, $\sigma_2^2$ считаем известными \textit{a priori}.
    \item При $n, m > 30$ (или при нормальности) по ЦПТ:
    $$
    \bar{X} \sim \mathcal{N}\!\left(\mu_1,\, \dfrac{\sigma_1^2}{n}\right), \qquad
    \bar{Y} \sim \mathcal{N}\!\left(\mu_2,\, \dfrac{\sigma_2^2}{m}\right)
    $$
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Параметр $\theta$ и его оценка

\begin{itemize}
    \item Нас интересует разность истинных средних:
    $$
      \theta = \mu_1 - \mu_2
    $$
    \item Несмещённая точечная оценка: $\hat{\theta} = \bar{X} - \bar{Y}$.
    \item Свойства:
    $$
    E[\hat{\theta}] = \mu_1 - \mu_2, \qquad Var[\hat{\theta}] = \frac{\sigma_1^2}{n} + \frac{\sigma_2^2}{m}
    $$
    \item Разность нормальных — нормальная:
    $$
    \hat{\theta} \sim \mathcal{N}\!\left(\mu_1 - \mu_2,\; \dfrac{\sigma_1^2}{n} + \dfrac{\sigma_2^2}{m}\right)
    $$
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Пример 3: левосторонний тест

Интернет-магазин сравнивает текущий дизайн сайта с новым. Вопрос: выше ли средняя стоимость заказа при новом дизайне? Дисперсии стоимости известны из прошлых экспериментов.

\begin{itemize}
    \item Данные:
    \begin{itemize}
        \item Группа 1 (текущий дизайн): $n = 100$, $\bar{x}_1 = 85$, $\sigma_1 = 15$
        \item Группа 2 (новый дизайн): $m = 100$, $\bar{x}_2 = 92$, $\sigma_2 = 18$
    \end{itemize}
    \item Гипотезы:
    \begin{itemize}
        \item $H_0: \mu_1 = \mu_2$
        \item $H_1: \mu_1 < \mu_2$
    \end{itemize}
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Сведение к одной случайной величине

\begin{itemize}
    \item Сравниваем $\mu_1$ и $\mu_2$ через $\theta = \mu_1 - \mu_2$ и оценку $\hat{\theta} = \bar{X} - \bar{Y}$.
    \item Если $\mu_1 = \mu_2$, то $E[\hat{\theta}] = 0$; если $\mu_1 < \mu_2$, то $E[\hat{\theta}] < 0$.
    \item Значит тест о разности средних — это тест для $\theta$:
    $$
    H_0: \; \theta = 0, \qquad H_1: \; \theta < 0
    $$
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Левосторонний тест

Для тестирования $H_0: \theta = 0$ против $H_1: \theta < 0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta}=\bar{X}-\bar{Y}\sim\mathcal{N}\!\left(0,\,\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}\right)$}
    \end{equation*}
    \item Общая идея: отклонять $H_0$, если $\bar{x}_1-\bar{x}_2$ достаточно мало, \textit{т.е.} $\bar{x}_1-\bar{x}_2 < K$.
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Критическая область: откуда берётся формула

\begin{center}
{\Large
$
\displaystyle
P_{H_0}\left( \hat{\theta} < K \right) = \alpha
$
}
\end{center}

\vspace{1em}
Идея та же, что и раньше: калибруем границу $K$ так, чтобы вероятность ложного отклонения при верной $H_0$ равнялась $\alpha$.

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Левосторонний тест

\begin{itemize}
    \item Преобразование к стандартному нормальному:
    $$
    P_{H_0}(\hat{\theta} < K)
    = P_{H_0}\!\left(
    \colorbox{red!20}{$\dfrac{\hat{\theta}}{\sqrt{\sigma_1^2/n+\sigma_2^2/m}}$}
    <
    \colorbox{green!20}{$\dfrac{K}{\sqrt{\sigma_1^2/n+\sigma_2^2/m}}$}
    \right)
    = P\!\left(\colorbox{red!20}{$Z$} < \colorbox{green!20}{$-z_{\alpha}$}\right)
    $$
    \item Граница в исходных единицах и score:
    $$
    \colorbox{green!20}{$K$} = -\,z_{\alpha}\sqrt{\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}}, \quad
    z_{\text{score}} = \frac{\bar{x}_1-\bar{x}_2}{\sqrt{\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}}}
    $$
    \item Правило принятия решения: отклонить $H_0$, если $\bar{x}_1-\bar{x}_2 < K$, или если $z_{\text{score}} < -z_{\alpha}$
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Пример 3: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu_1 = \mu_2$ против $H_1: \mu_1 < \mu_2$ (левосторонний тест)
    \item \textbf{Данные}: $n=m=100$, $\bar{x}_1=85$, $\bar{x}_2=92$, $\sigma_1=15$, $\sigma_2=18$, $\alpha=0.05$
    \item \textbf{Критическая область}: $z_{0.05}=1.645$
    $$
    K = -1.645\sqrt{\tfrac{15^2}{100}+\tfrac{18^2}{100}} \approx -3.85
    $$
    \item \textbf{Решение}: $\bar{x}_1-\bar{x}_2 = -7 < K \approx -3.85$, поэтому отклоняем $H_0$.
    \item \textbf{Через score}: $z_{\text{score}} \approx -2.99 < -1.645$, поэтому тоже отклоняем $H_0$.
    \item \textbf{Вывод}: Есть статистически значимые основания считать, что новый дизайн увеличивает среднюю стоимость заказа.
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Пример 4: двусторонний тест

Тот же магазин не уверен заранее, какой дизайн лучше, и хочет проверить, \textit{отличается} ли средняя стоимость заказа.

\begin{itemize}
    \item Данные:
    \begin{itemize}
        \item Группа 1 (текущий дизайн): $n = 100$, $\bar{x}_1 = 88$, $\sigma_1 = 15$
        \item Группа 2 (новый дизайн): $m = 100$, $\bar{x}_2 = 92$, $\sigma_2 = 18$
    \end{itemize}
    \item Гипотезы:
    \begin{itemize}
        \item $H_0: \mu_1 = \mu_2$
        \item $H_1: \mu_1 \neq \mu_2$
    \end{itemize}
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Двусторонний тест

Для тестирования $H_0: \theta = 0$ против $H_1: \theta \neq 0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta}=\bar{X}-\bar{Y}\sim\mathcal{N}\!\left(0,\,\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}\right)$}
    \end{equation*}
    \item Общая идея: отклонять $H_0$, если разность $\bar{x}_1-\bar{x}_2$ слишком велика по модулю.
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Критическая область на шкале $Z$

\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$|Z|$} > \colorbox{blue!20}{$z_{\alpha/2}$} \right) = \alpha
$
}
\end{center}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Двусторонний тест через score

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta}\sim\mathcal{N}\!\left(0,\,\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}\right)$}
    \end{equation*}
    \item Score — стандартизация реализации:
    $$
    z_{\text{score}} = \frac{\bar{x}_1-\bar{x}_2}{\sqrt{\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}}}
    $$
    \item Правило принятия решения: отклонить $H_0$, если $|z_{\text{score}}| > z_{\alpha/2}$.
\end{itemize}

## Гипотезы о разности математических ожиданий при известных дисперсиях
### Пример 4: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu_1 = \mu_2$ против $H_1: \mu_1 \neq \mu_2$ (двусторонний тест)
    \item \textbf{Данные}: $n=m=100$, $\bar{x}_1=88$, $\bar{x}_2=92$, $\sigma_1=15$, $\sigma_2=18$, $\alpha=0.05$
    \item \textbf{Критическое значение}: $z_{0.025}=1.96$
    \item \textbf{Score}: $|z_{\text{score}}| \approx 1.71 < 1.96$, поэтому не отклоняем $H_0$.
    \item \textbf{Вывод}: Недостаточно оснований утверждать, что средние стоимости заказов статистически значимо отличаются.
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Схема постановки

\begin{center}
\begin{tikzpicture}[
  x=1cm, y=1cm, >=Stealth,
  processX/.style={circle, draw=blue!55!black, very thick, fill=blue!8,
                   minimum size=2.1cm, align=center, font=\small},
  processY/.style={circle, draw=teal!60!black, very thick, fill=teal!10,
                   minimum size=2.1cm, align=center, font=\small},
  sampleX/.style={draw=blue!45!black, thick, rounded corners=3pt, fill=blue!4,
                  minimum width=3.4cm, minimum height=1.05cm, align=center, font=\small},
  sampleY/.style={draw=teal!50!black, thick, rounded corners=3pt, fill=teal!5,
                  minimum width=3.4cm, minimum height=1.05cm, align=center, font=\small},
  interest/.style={align=center, font=\normalsize}
]
  % неизвестные процессы
  \node[processX] (X) at (0,2.4) {$X$\\[0.15em]{\footnotesize $E[X]=\mu_1$}\\[-0.05em]{\footnotesize $Var[X]=\sigma_1^2$}};
  \node[processY] (Y) at (8.2,2.4) {$Y$\\[0.15em]{\footnotesize $E[Y]=\mu_2$}\\[-0.05em]{\footnotesize $Var[Y]=\sigma_2^2$}};

  % что сравниваем
  \node[interest] (theta) at (4.1,2.4) {%
    интересует\\[0.2em]
    $\theta = \mu_1 - \mu_2$
  };
  \draw[gray!55, densely dashed] (X) -- (theta);
  \draw[gray!55, densely dashed] (theta) -- (Y);

  % выборки
  \node[sampleX] (sx) at (1.3,0) {$X_1,\ldots,X_n$};
  \node[sampleY] (sy) at (6.9,0) {$Y_1,\ldots,Y_m$};

  \draw[->, very thick, blue!55!black] (X.south) to[out=-70,in=110] (sx.north);
  \draw[->, very thick, teal!60!black] (Y.south) to[out=-110,in=70] (sy.north);

  \node[font=\footnotesize, gray!60!black] at (4.1,-0.85) {%
    наблюдаем только выборки; $\mu_1$, $\mu_2$, $\sigma_1^2$, $\sigma_2^2$ неизвестны
  };
\end{tikzpicture}
\end{center}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Начальные предположения

\begin{itemize}
    \item Та же постановка, что и выше: сравниваем $\mu_1$ и $\mu_2$ через $\theta=\mu_1-\mu_2$.
    \item Две независимые выборки: $\mathcal{X} = \{X_1, \ldots, X_n\}$, $\mathcal{Y} = \{Y_1, \ldots, Y_m\}$.
    \item Параметры: $\mu_1 \equiv E[X_i]$, $\sigma_1^2 \equiv Var[X_i]$, и $\mu_2 \equiv E[Y_i]$, $\sigma_2^2 \equiv Var[Y_i]$.
    \item Теперь дисперсии $\sigma_1^2$, $\sigma_2^2$ \textbf{неизвестны} и не обязаны быть равными.
    \item При $n, m > 30$ (или при нормальности) по ЦПТ:
    $$
    \bar{X} \sim \mathcal{N}\!\left(\mu_1,\, \dfrac{\sigma_1^2}{n}\right), \qquad
    \bar{Y} \sim \mathcal{N}\!\left(\mu_2,\, \dfrac{\sigma_2^2}{m}\right)
    $$
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Параметр $\theta$ и его оценка

\begin{itemize}
    \item Нас интересует разность истинных средних:
    $$
      \theta = \mu_1 - \mu_2
    $$
    \item Для неё существует несмещённая точечная оценка: $\hat{\theta} = \bar{X} - \bar{Y}$.
    \item Свойства:
    $$
    E[\hat{\theta}] = \mu_1 - \mu_2, \qquad Var[\hat{\theta}] = \frac{\sigma_1^2}{n} + \frac{\sigma_2^2}{m}
    $$
    \item Разность нормальных — нормальная:
    $$
    \hat{\theta} \sim \mathcal{N}\!\left(\mu_1 - \mu_2,\; \dfrac{\sigma_1^2}{n} + \dfrac{\sigma_2^2}{m}\right)
    $$
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Пример 5: левосторонний тест

Интернет-магазин тестирует новый дизайн сайта против текущего. Вопрос: увеличивает ли новый дизайн среднюю стоимость заказа?

\begin{itemize}
    \item Данные:
    \begin{itemize}
        \item Группа 1 (текущий дизайн): $n = 100$, $\bar{x}_1 = 85$, $s_1 = 15$
        \item Группа 2 (новый дизайн): $m = 100$, $\bar{x}_2 = 92$, $s_2 = 18$
    \end{itemize}
    \item Гипотезы:
    \begin{itemize}
        \item $H_0: \mu_1 = \mu_2$
        \item $H_1: \mu_1 < \mu_2$
    \end{itemize}
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Сведение к одной случайной величине

\begin{itemize}
    \item Сравниваем $\mu_1$ и $\mu_2$ через $\theta = \mu_1 - \mu_2$ и оценку $\hat{\theta} = \bar{X} - \bar{Y}$.
    \item Если $\mu_1 = \mu_2$, то $E[\hat{\theta}] = 0$; если $\mu_1 < \mu_2$, то $E[\hat{\theta}] < 0$.
    \item Значит тест о разности средних — это тест для $\theta$:
    $$
    H_0: \; \theta = 0, \qquad H_1: \; \theta < 0
    $$
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Левосторонний тест (тест Уэлча)

Для тестирования $H_0: \theta = 0$ против $H_1: \theta < 0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta}=\bar{X}-\bar{Y}\sim\mathcal{N}\!\left(0,\,\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}\right)$},
    \quad
    \colorbox{red!20}{$\dfrac{\hat{\theta}}{\sqrt{\dfrac{S_1^2}{n}+\dfrac{S_2^2}{m}}}\sim t_{k}$}
    \end{equation*}
    \item Степени свободы (приближение Уэлча):
    $$
    k \approx \frac{(V_1 + V_2)^2}{\dfrac{V_1^2}{n-1} + \dfrac{V_2^2}{m-1}},
    \qquad V_1 = \frac{S_1^2}{n},\; V_2 = \frac{S_2^2}{m}
    $$
    \item Общая идея: отклонять $H_0$, если $\bar{x}_1-\bar{x}_2$ достаточно мало, \textit{т.е.} $\bar{x}_1-\bar{x}_2 < K$.
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Критическая область: откуда берётся формула

\begin{center}
{\Large
$
\displaystyle
P_{H_0}\left( \hat{\theta} < K \right) = \alpha
$
}
\end{center}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Критическая область на шкале $t$

\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$t$} < \colorbox{green!20}{$-t_{(k,\alpha)}$} \right) = \alpha
$
}
\end{center}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Левосторонний тест (тест Уэлча)

\begin{itemize}
    \item Преобразование к $t$-распределению:
    $$
    P_{H_0}(\hat{\theta} < K)
    = P\!\left(
    \colorbox{red!20}{$\dfrac{\hat{\theta}}{\sqrt{\frac{S_1^2}{n}+\frac{S_2^2}{m}}}$}
    <
    \colorbox{green!20}{$\dfrac{K}{\sqrt{\frac{S_1^2}{n}+\frac{S_2^2}{m}}}$}
    \right)
    = P\!\left(\colorbox{red!20}{$t$} < \colorbox{green!20}{$-t_{(k,\alpha)}$}\right)
    $$
    \item Граница в исходных единицах:
    $$
    \colorbox{green!20}{$K$} = -\,t_{(k,\alpha)}\sqrt{\dfrac{s_1^2}{n}+\dfrac{s_2^2}{m}}
    $$
    или через score:
    $$
    t_{\text{score}} = \frac{\bar{x}_1-\bar{x}_2}{\sqrt{\dfrac{s_1^2}{n}+\dfrac{s_2^2}{m}}}
    $$
    \item Правило принятия решения: отклонить $H_0$, если $\bar{x}_1-\bar{x}_2 < K$, или если $t_{\text{score}} < -t_{(k,\alpha)}$
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Пример 5: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu_1 = \mu_2$ против $H_1: \mu_1 < \mu_2$ (левосторонний тест)
    \item \textbf{Данные}: $n=m=100$, $\bar{x}_1=85$, $\bar{x}_2=92$, $s_1=15$, $s_2=18$, $\alpha=0.05$
    \item \textbf{Степени свободы}: $V_1=2.25$, $V_2=3.24$, $k\approx 192$
    \item \textbf{Критическая область}: $t_{(192,0.05)}\approx 1.653$
    $$
    K = -1.653\sqrt{\tfrac{15^2}{100}+\tfrac{18^2}{100}} \approx -3.87
    $$
    \item \textbf{Решение}: $\bar{x}_1-\bar{x}_2 = -7 < K \approx -3.87$, поэтому отклоняем $H_0$.
    \item \textbf{Через score}: $t_{\text{score}} \approx -2.99 < -1.653$, поэтому тоже отклоняем $H_0$.
    \item \textbf{Вывод}: Есть статистически значимые основания считать, что новый дизайн увеличивает среднюю стоимость заказа.
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Пример 6: двусторонний тест

Производственная компания сравнивает среднее время производства единицы продукции на двух заводах.

\begin{itemize}
    \item Данные:
    \begin{itemize}
        \item Группа 1 (завод A): $n = 100$, $\bar{x}_1 = 45$, $s_1 = 8$
        \item Группа 2 (завод B): $m = 80$, $\bar{x}_2 = 42$, $s_2 = 7$
    \end{itemize}
    \item Гипотезы:
    \begin{itemize}
        \item $H_0: \mu_1 = \mu_2$
        \item $H_1: \mu_1 \neq \mu_2$
    \end{itemize}
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Двусторонний тест (тест Уэлча)

Для тестирования $H_0: \theta = 0$ против $H_1: \theta \neq 0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\hat{\theta}=\bar{X}-\bar{Y}\sim\mathcal{N}\!\left(0,\,\dfrac{\sigma_1^2}{n}+\dfrac{\sigma_2^2}{m}\right)$},
    \quad
    \colorbox{red!20}{$\dfrac{\hat{\theta}}{\sqrt{\dfrac{S_1^2}{n}+\dfrac{S_2^2}{m}}}\sim t_{k}$}
    \end{equation*}
    \item Степени свободы Уэлча:
    $$
    k \approx \frac{(V_1 + V_2)^2}{\dfrac{V_1^2}{n-1} + \dfrac{V_2^2}{m-1}},
    \qquad V_1 = \frac{S_1^2}{n},\; V_2 = \frac{S_2^2}{m}
    $$
    \item Общая идея: отклонять $H_0$, если разность $\bar{x}_1-\bar{x}_2$ слишком велика по модулю.
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Критическая область на шкале $t$

\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$|t|$} > \colorbox{blue!20}{$t_{(k,\alpha/2)}$} \right) = \alpha
$
}
\end{center}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Двусторонний тест через score

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}:
    \begin{equation*}
    \colorbox{red!20}{$\dfrac{\hat{\theta}}{\sqrt{\dfrac{S_1^2}{n}+\dfrac{S_2^2}{m}}}\sim t_{k}$}
    \end{equation*}
    \item Score — реализация этой статистики:
    $$
    t_{\text{score}} = \frac{\bar{x}_1-\bar{x}_2}{\sqrt{\dfrac{s_1^2}{n}+\dfrac{s_2^2}{m}}}
    $$
    \item Правило принятия решения: отклонить $H_0$, если $|t_{\text{score}}| > t_{(k,\alpha/2)}$.
\end{itemize}

## Гипотезы о разности математических ожиданий при неизвестных дисперсиях
### Пример 6: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu_1 = \mu_2$ против $H_1: \mu_1 \neq \mu_2$ (двусторонний тест)
    \item \textbf{Данные}: $n=100$, $m=80$, $\bar{x}_1=45$, $\bar{x}_2=42$, $s_1=8$, $s_2=7$, $\alpha=0.05$
    \item \textbf{Степени свободы}: $V_1=0.64$, $V_2=0.613$, $k\approx 175$
    \item \textbf{Критическое значение}: $t_{(175,0.025)}\approx 1.976$
    \item \textbf{Score}: $|t_{\text{score}}| \approx 2.68 > 1.976$, поэтому отклоняем $H_0$.
    \item \textbf{Вывод}: Есть статистически значимые основания считать, что средние времена производства на заводах различаются.
\end{itemize}
