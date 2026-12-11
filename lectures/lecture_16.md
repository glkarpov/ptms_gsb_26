---
title: "Теория вероятностей и математическая статистика"
subtitle: "Введение в тестирование гипотез. Гипотезы об одном параметре."
institute: "Программы БИ, УЦП, ТАДвБ ВШБ ВШЭ."
author: "Глеб Карпов"
format: 
    beamer:
        pdf-engine: xelatex
        aspectratio: 169
        fontsize: 9pt
        theme: Singapore
        fonmttheme: serif
        section-titles: true
        incremental: true
        include-in-header: ../files/xeheader.tex  # Custom LaTeX commands and preamble
---

## Мотивация: научная проверка гипотезы
### Сложение скоростей по Галилею

\begin{center}
\begin{tikzpicture}[x=1cm,y=1cm,>=Stealth]
    % земля / рельсы
    \draw[thick] (-0.2,0) -- (11.2,0);
    \foreach \x in {0.3,1.1,...,10.7} {
        \draw[gray!60] (\x,0) -- ++(0.25,-0.25);
    }

    % тележка
    \draw[thick, fill=blue!15] (2.2,0.35) rectangle (5.6,1.55);
    \draw[thick, fill=gray!40] (2.7,0.35) circle (0.28);
    \draw[thick, fill=gray!40] (5.1,0.35) circle (0.28);
    \node at (3.9,1.05) {\small тележка};

    % скорость тележки относительно земли
    \draw[->, very thick, blue!70!black] (5.75,0.95) -- (7.55,0.95)
        node[midway, above] {$v_1$};
    \node[blue!70!black, align=center, font=\footnotesize] at (8.7,0.95)
        {скорость тележки\\относительно земли};

    % человек на тележке бросает мяч вперёд
    \fill[orange!70!black] (4.55,1.75) circle (0.16);
    \draw[thick, orange!70!black] (4.55,1.59) -- (4.55,1.15);
    \draw[->, very thick, red!70!black] (4.85,1.85) -- (6.55,1.85)
        node[midway, above] {$v_2$};
    \node[red!70!black, align=left, font=\footnotesize] at (8.55,2.15)
        {скорость мяча\\относительно тележки};

    % мяч
    \fill[black!70] (6.7,1.85) circle (0.12);

    % итог по Галилею
    \node[align=center] at (5.5,-0.85) {%
        \textbf{Гипотеза Галилея:}\\[0.25em]
        скорость мяча относительно земли $= v_1 + v_2$
    };
\end{tikzpicture}
\end{center}

\vspace{0.5em}
\begin{center}
\fcolorbox{blue!35!black}{blue!6}{%
\begin{minipage}{0.92\textwidth}
\centering\footnotesize
Несколько столетий люди были уверены, что данное утверждение --- абсолютная истина.

Это подтверждалось жизнью: на этом принципе строилась промышленная революция.
\end{minipage}}
\end{center}

## Мотивация: научная проверка гипотезы
### А что, если вместо мяча — свет?

\begin{columns}[T]
\begin{column}{0.48\textwidth}
\begin{center}
{\footnotesize классика: тележка}
\end{center}
\vspace{0.2em}
\begin{center}
\begin{tikzpicture}[scale=0.72, x=1cm,y=1cm,>=Stealth]
    \draw[thick] (0,0) -- (7.2,0);
    \draw[thick, fill=blue!15] (1.0,0.3) rectangle (3.4,1.25);
    \draw[thick, fill=gray!40] (1.4,0.3) circle (0.22);
    \draw[thick, fill=gray!40] (3.0,0.3) circle (0.22);
    \draw[->, very thick, blue!70!black] (3.55,0.8) -- (5.1,0.8)
        node[midway, above] {\small $v_1$};
    \fill[orange!70!black] (2.7,1.4) circle (0.12);
    \draw[->, very thick, red!70!black] (2.95,1.55) -- (4.5,1.55)
        node[midway, above] {\small $v_2$};
    \fill[black!70] (4.65,1.55) circle (0.1);
    \node[align=center, font=\footnotesize] at (3.5,-1.55) {%
        \textbf{Скорость мяча для стороннего наблюдателя:}\\[0.35em]
        Согласно принципу Галилея:\\
        $v_1+v_2$\\[0.3em]
        После проведения эксперимента:\\
        так и есть, $v_1+v_2$
    };
\end{tikzpicture}
\end{center}
\end{column}
\begin{column}{0.48\textwidth}
\begin{center}
{\footnotesize Вместо тележки - Земля: вместо шарика - свет}
\end{center}
\vspace{0.2em}
\begin{center}
\begin{tikzpicture}[scale=0.72, x=1cm,y=1cm,>=Stealth]
    % Земля
    \draw[thick, fill=green!25] (2.0,1.0) circle (0.85);
    \node at (2.0,1.0) {\small Земля};
    % движение Земли
    \draw[->, very thick, blue!70!black] (2.95,0.55) -- (4.6,0.55)
        node[midway, below] {\small $v_{\oplus}$};

    % луч света стартует с поверхности Земли (параллельно $v_{\oplus}$)
    \fill[yellow!80!orange] (2.82,1.35) circle (0.09);
    \draw[->, very thick, red!70!black] (2.95,1.35) -- (5.7,1.35)
        node[midway, above] {\small $c$};
    \fill[yellow!80!orange] (5.85,1.35) circle (0.1);

    \node[align=center, font=\footnotesize] at (3.7,-1.55) {%
        \textbf{Скорость света для наблюдателя вне Земли:}\\[0.35em]
        Согласно принципу Галилея:\\
        $v_{\oplus}+c$\\[0.3em]
        После проведения эксперимента:\\
        осталось $c$, а не $v_{\oplus}+c$
    };
\end{tikzpicture}
\end{center}
\end{column}
\end{columns}

\vspace{0.45em}
\begin{center}
\fcolorbox{red!45!black}{red!6}{%
\begin{minipage}{0.92\textwidth}
\centering\footnotesize
Но когда люди захотели повторить такой эксперимент на <<чуть-чуть>> большем масштабе,
всё развалилось.

Скорости не складывались. Старая гипотеза дала сбой.

После накопления противоречащих данных появилась новая гипотеза о сложении скоростей — уже у Альберта Эйнштейна. Это один из самых ярких примеров проверки научной гипотезы.
\end{minipage}}
\end{center}

## Основы тестирования гипотез

Пусть $X_1, \ldots, X_n$ — случайная выборка независимых случайных величин $X_i$ с функцией плотности $f_X(x|\theta)$, где $\theta$ — неизвестный параметр распределения $X_i$.

Имя параметра $\theta$ — это просто общее обозначение для многих возможных вариантов, мы будем работать с параметрами $\mu$ и $p$, как и раньше.

Задача тестирования гипотез задаётся разбиением пространства параметров $\Theta$ на два непересекающихся подмножества:
$\Theta = \Theta_0 \cup \Theta_1$, $\Theta_0 \cap \Theta_1 = \emptyset$

Две гипотезы формулируются следующим образом:
$$
H_0: \theta \in \Theta_0 \qquad \quad H_1: \theta \in \Theta_1
$$

где:
\begin{itemize}
    \item $H_0$ — нулевая гипотеза
    \item $H_1$ — альтернативная гипотеза
\end{itemize}

## Левосторонний тест
### Область $\Theta_1$ левее консервативного мнения о параметре

\begin{center}
\begin{tikzpicture}[scale=1.15]
    \draw[->, thick] (0,0) -- (10.6,0) node[right] {$\theta$};
    \foreach \x in {1,2,...,9} {
        \draw (\x,0.08) -- (\x,-0.08);
    }
    \fill[gray!85, opacity=0.85] (0,-0.55) rectangle (10.2,0.55);
    \fill[orange!80, opacity=0.55] (0.15,-0.22) rectangle (6.35,0.22);
    \draw[fill=blue] (6.5,0) circle (2.4pt) node[above=7pt] {$\Theta_0$};
    \node[below=10pt] at (3.2,0) {\small $\Theta_1$};
\end{tikzpicture}
\end{center}

## Правосторонний тест
### Область $\Theta_1$ правее консервативного мнения о параметре

\begin{center}
\begin{tikzpicture}[scale=1.15]
    \draw[->, thick] (0,0) -- (10.6,0) node[right] {$\theta$};
    \foreach \x in {1,2,...,9} {
        \draw (\x,0.08) -- (\x,-0.08);
    }
    \fill[gray!85, opacity=0.85] (0,-0.55) rectangle (10.2,0.55);
    \fill[orange!80, opacity=0.55] (2.65,-0.22) rectangle (10.05,0.22);
    \draw[fill=blue] (2.5,0) circle (2.4pt) node[above=7pt] {$\Theta_0$};
    \node[below=10pt] at (6.3,0) {\small $\Theta_1$};
\end{tikzpicture}
\end{center}

## Двусторонний тест
### Область $\Theta_1$ левее или правее консервативного мнения о параметре

\begin{center}
\begin{tikzpicture}[scale=1.15]
    \draw[->, thick] (0,0) -- (10.6,0) node[right] {$\theta$};
    \foreach \x in {1,2,...,9} {
        \draw (\x,0.08) -- (\x,-0.08);
    }
    \fill[gray!85, opacity=0.85] (0,-0.55) rectangle (10.2,0.55);
    \fill[orange!80, opacity=0.55] (0.15,-0.22) rectangle (4.85,0.22);
    \fill[orange!80, opacity=0.55] (5.15,-0.22) rectangle (10.05,0.22);
    \draw[fill=blue] (5,0) circle (2.4pt) node[above=7pt] {$\Theta_0$};
    \node[below=10pt] at (2.4,0) {\small $\Theta_1$};
    \node[below=10pt] at (7.6,0) {\small $\Theta_1$};
\end{tikzpicture}
\end{center}

## Процедура тестирования гипотез

Процедура тестирования гипотез определяет:
\begin{itemize}
    \item При каких значениях выборки не отклонять $H_0$
    \item При каких значениях выборки отклонять $H_0$ в пользу $H_1$
\end{itemize}

## Возможные исходы

Четыре возможных исхода в тестировании гипотез:

| Решение | $H_0$ верна | $H_0$ неверна |
|----------|---------------|----------------|
| Принять $H_0$ | правильно | Ошибка II рода |
| Отклонить $H_0$ | Ошибка I рода | правильно |

Вероятность ошибки I рода = уровень значимости ($\alpha$).

Обычно $\alpha = 0.05$

## Философские замечания

\begin{itemize}
    \item Никогда не утверждать категорично, что одна из двух гипотез верна
    \item "Принять $H_0$" на самом деле означает "Пока что не отклонять $H_0$"
    \item Одиночный эксперимент не может выступить абсолютным подтверждением гипотезы
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии

Предположения:
\begin{enumerate}
    \item Случайная выборка $\mathcal{X} = \{X_1, \ldots, X_n\}$ из неизвестного распределения с $\mu \equiv E[X_i]$, и $\sigma^2 \equiv \text{Var }[X_i]$,
    \item Истинную дисперсию считаем известной,
    \item Либо: большая выборка ($n > 30$), либо исследуемый случайный процесс имеет нормальное распределение
\end{enumerate}

 

## Гипотезы о математическом ожидании при известной дисперсии
### Пример 1: левосторонний тест

Исследовательская команда изучает популяции жирафов. Исследователи верят, что средняя длина шеи жирафов огромная — около 20 метров. Однако в выборке было получено выборочное среднее 2.8 метров. Команда хочет проверить, действительно ли средняя длина шеи меньше того значения, в которое они верят.
\begin{itemize}
    \item Случайная величина для анализа: $X$ — длина шеи. Дисперсию $X$ предположим известной и правдивой.
    \item Предполагается, что длины шеи следуют нормальному распределению.
\end{itemize}
Данные:
\begin{itemize}
    \item Выборка: $n = 20$ жирафов
    \item Выборочное среднее: $\bar{x} = 2.8$ метров
    \item Известная дисперсия $X$: $\text{Var }[X] = 0.16$.
\end{itemize}
Гипотезы:
\begin{itemize}
    \item $H_0: \mu = 20$
    \item $H_1: \mu < 20$
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Левосторонний тест

Для тестирования $H_0: \mu = \mu_0$ против $H_1: \mu < \mu_0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}, когда мы безраздельно верим в то, что она верна: 
    \begin{equation*}
    \colorbox{red!20}{$\bar{X} \sim \mathcal{N} \left( \mu_0, \frac{\sigma^2}{n} \right)$}
    \end{equation*}
\end{itemize}

\begin{center}
\includegraphics[width=0.78\textwidth]{../files/h0_null_density.pdf}
\end{center}

## Гипотезы о математическом ожидании при известной дисперсии
### Критическая область: откуда берётся формула

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/h0_left_critical_region.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P_{H_0} \left( \bar{X} < K \right) = \alpha
$
}
\end{center}

## Гипотезы о математическом ожидании при известной дисперсии
### Критическая область на шкале $Z$

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/z_left_critical.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$Z$} < \colorbox{green!20}{$-z_{\alpha}$} \right) = \alpha
$
}
\end{center}

## Гипотезы о математическом ожидании при известной дисперсии
### Левосторонний тест

\begin{itemize}
    \item Преобразование:
    $$
    P_{H_0}(\bar{X} < K) = P_{H_0}\left(\colorbox{red!20}{$\frac{\bar{X} - \mu_0}{\frac{\sigma}{\sqrt{n}}}$} < \colorbox{green!20}{$\frac{K - \mu_0}{\frac{\sigma}{\sqrt{n}}}$} \right) = P\left(\colorbox{red!20}{$Z$} < \colorbox{green!20}{$-z_{\alpha}$}\right)
    $$

    \item Граница критической области:
    $$
    \colorbox{green!20}{$K$} = \mu_0 - z_{\alpha}\frac{\sigma}{\sqrt{n}}
    $$

    \item Правило принятия решения: Отклонить $H_0$, если $\bar{x} < K$
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Пример 1: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu = 20$ против $H_1: \mu < 20$ (левосторонний тест)
    
    \item \textbf{Данные}: $\mu_0 = 20$, $\sigma = 0.4$, $n = 20$, $\bar{x} = 2.8$, $\alpha = 0.05$
    
    \item \textbf{Критическая область}: $z_{0.05} = 1.645$
    $$
    K = 20 - 1.645 \cdot \frac{0.4}{\sqrt{20}} \approx 19.853
    $$
    
    \item \textbf{Решение}: $\bar{x} = 2.8 < K = 19.853$, поэтому отклоняем $H_0$.
    
    \item \textbf{Вывод}: Имеются достаточно статистически значимые основания для утверждения, что средняя длина шеи жирафов меньше $20$ метров. Консервативная гипотеза отклоняется в пользу альтернативной.
\end{itemize}


## Гипотезы о математическом ожидании при известной дисперсии
### Пример 2: правосторонний тест

Исследовательская команда изучает популяции жирафов. Исследователи верят, что средняя длина шеи жирафов составляет $0.5$ метра. Однако при наблюдении выборки было получено выборочное среднее $2.8$ метров. Команда хочет проверить, действительно ли средняя длина шеи больше ожидаемых $0.5$ м.
\begin{itemize}
    \item Случайная величина для анализа: $X$ — длина шеи. Дисперсия $X$ известна из предыдущих исследований.
    \item Предполагается, что длины шеи следуют нормальному распределению.
\end{itemize}
Данные:
\begin{itemize}
    \item Выборка: $n = 20$ жирафов
    \item Выборочное среднее: $\bar{x} = 2.8$ метров
    \item Известная дисперсия $X$: $\text{Var }[X] = 0.01$.
\end{itemize}
Гипотезы:
\begin{itemize}
    \item $H_0: \mu = 0.5$
    \item $H_1: \mu > 0.5$
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Правосторонний тест

Для тестирования $H_0: \mu = \mu_0$ против $H_1: \mu > \mu_0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}, когда мы безраздельно верим в то, что она верна: 
    \begin{equation*}
    \colorbox{red!20}{$\bar{X} \sim \mathcal{N} \left( \mu_0, \frac{\sigma^2}{n} \right)$}
    \end{equation*}

    \item Общая идея: отклонять $H_0$, если свидетельство $\bar{x}$ достаточно велико, \textit{т.е.} $\bar{x} > K$. Как выбрать $K$?
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Критическая область: откуда берётся формула

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/h0_right_critical_region.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P_{H_0} \left( \bar{X} > K \right) = \alpha
$
}
\end{center}

## Гипотезы о математическом ожидании при известной дисперсии
### Критическая область на шкале $Z$

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/z_right_critical.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$Z$} > \colorbox{blue!20}{$z_{\alpha}$} \right) = \alpha
$
}
\end{center}

## Гипотезы о математическом ожидании при известной дисперсии
### Правосторонний тест

\begin{itemize}
    \item Преобразование:
    $$
    P_{H_0}(\bar{X} > K) = P_{H_0}\left(\colorbox{red!20}{$\frac{\bar{X} - \mu_0}{\frac{\sigma}{\sqrt{n}}}$} > \colorbox{blue!20}{$\frac{K - \mu_0}{\frac{\sigma}{\sqrt{n}}}$} \right) = P\left(\colorbox{red!20}{$Z$} > \colorbox{blue!20}{$z_{\alpha}$}\right)
    $$

    \item В итоге, критическая (отклоняющая) граница:
    $$
    \colorbox{blue!20}{$K$} = \mu_0 + z_{\alpha}\frac{\sigma}{\sqrt{n}}
    $$

    \item Правило принятия решения: Отклонить $H_0$, если $\bar{x} > K$
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Пример 2: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu = 0.5$ против $H_1: \mu > 0.5$ (правосторонний тест)
    
    \item \textbf{Данные}: $\mu_0 = 0.5$, $\sigma = 0.1$, $n = 20$, $\bar{x} = 2.8$, $\alpha = 0.05$
    
    \item \textbf{Критическая область}: $z_{0.05} = 1.645$
    $$
    K = 0.5 + 1.645 \cdot \frac{0.1}{\sqrt{20}} \approx 0.537
    $$
    
    \item \textbf{Решение}: $\bar{x} = 2.8 > K = 0.537$, поэтому отклоняем $H_0$.
    
    \item \textbf{Вывод}: Имеются достаточно статистически значимые основания для утверждения, что средняя длина шеи жирафов больше $0.5$ метра. Консервативная гипотеза отклоняется в пользу альтернативной.
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Пример 3: двусторонний тест

Исследовательская команда изучает популяции жирафов. По устаревшей энциклопедии средняя длина шеи жирафов составляет $8$ метров. Исследователи не уверены, больше она или меньше, и хотят проверить, отличается ли истинная средняя длина шеи от этого значения. Из предыдущих исследований известно стандартное отклонение длины шеи — $2.5$ метра.

Была проанализирована случайная выборка из $50$ жирафов, и средняя длина шеи оказалась равной $7.2$ метра. Команде нужно определить, является ли это различие с энциклопедическим значением статистически значимым.
\begin{itemize}
    \item Случайная величина для анализа: $X$ — длина шеи. Дисперсия $X$ известна из предыдущих исследований.
    \item Предполагается, что длины шеи следуют нормальному распределению.
\end{itemize}
Данные:
\begin{itemize}
    \item Выборка: $n = 50$ жирафов
    \item Выборочное среднее: $\bar{x} = 7.2$ метров
    \item Известное стандартное отклонение: $\sigma = 2.5$ метров
\end{itemize}
Гипотезы:
\begin{itemize}
    \item $H_0: \mu = 8$ (средняя длина шеи равна энциклопедическому значению)
    \item $H_1: \mu \neq 8$ (средняя длина шеи отличается от энциклопедического значения)
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Двусторонний тест

Для тестирования $H_0: \mu = \mu_0$ против $H_1: \mu \neq \mu_0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}, когда мы безраздельно верим в то, что она верна: 
    \begin{equation*}
    \colorbox{red!20}{$\bar{X} \sim \mathcal{N} \left( \mu_0, \frac{\sigma^2}{n} \right)$}
    \end{equation*}
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Критическая область: откуда берётся формула

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/h0_two_sided_critical_region.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P_{H_0} \left( \bar{X} > K_R \right) = \tfrac{\alpha}{2},
\quad
P_{H_0} \left( \bar{X} < K_L \right) = \tfrac{\alpha}{2}
$
}
\end{center}

## Гипотезы о математическом ожидании при известной дисперсии
### Критическая область на шкале $Z$

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/z_two_sided_critical.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$Z$} < \colorbox{green!20}{$-z_{\alpha/2}$} \right)
=
P\left( \colorbox{red!20}{$Z$} > \colorbox{blue!20}{$z_{\alpha/2}$} \right)
=
\tfrac{\alpha}{2}
$
}
\end{center}

## Гипотезы о математическом ожидании при известной дисперсии
### Двусторонний тест

\begin{itemize}
    \item Эквивалентно: $P_{H_0} \left( K_L < \bar{X} < K_R \right) = 1 - \alpha$.

    \item Преобразование:
    \begin{equation*}
    P_{H_0} \left( \colorbox{green!20}{$K_L$} < \colorbox{red!20}{$\bar{X}$} < \colorbox{blue!20}{$K_R$} \right)
    =
    P_{H_0}\left(
    \colorbox{green!20}{$\frac{K_L - \mu_0}{\frac{\sigma}{\sqrt{n}}}$}
    <
    \colorbox{red!20}{$\frac{\bar{X} - \mu_0}{\frac{\sigma}{\sqrt{n}}}$}
    <
    \colorbox{blue!20}{$\frac{K_R - \mu_0}{\frac{\sigma}{\sqrt{n}}}$}
    \right)
    =
    P\left(\colorbox{green!20}{$-z_{\alpha / 2}$} < \colorbox{red!20}{$Z$} < \colorbox{blue!20}{$z_{\alpha / 2}$}\right)
    \end{equation*}
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Двусторонний тест

\begin{itemize}
    \item Границы критической области:
    $$
    \colorbox{green!20}{$K_L$} = \mu_0 - z_{\alpha / 2}\frac{\sigma}{\sqrt{n}},
    \qquad
    \colorbox{blue!20}{$K_R$} = \mu_0 + z_{\alpha / 2}\frac{\sigma}{\sqrt{n}}.
    $$

    \item Правило принятия решения: Отклонить $H_0$, если $\bar{x} < K_L$ или если $\bar{x} > K_R$.
\end{itemize}

## Гипотезы о математическом ожидании при известной дисперсии
### Пример 3: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu = 8$ против $H_1: \mu \neq 8$ (двусторонний тест)
    
    \item \textbf{Данные}: $\mu_0 = 8$, $\sigma = 2.5$, $n = 50$, $\bar{x} = 7.2$, $\alpha = 0.05$
    
    \item \textbf{Критическая область}: $z_{0.025} = 1.96$
    $$
    K_L = 8 - 1.96 \cdot \frac{2.5}{\sqrt{50}} \approx 7.31, \quad K_R = 8 + 1.96 \cdot \frac{2.5}{\sqrt{50}} \approx 8.69
    $$
    
    \item \textbf{Решение}: $\bar{x} = 7.2 < K_L = 7.31$, поэтому отклоняем $H_0$.
    
    \item \textbf{Вывод}: Имеются достаточно статистически значимые основания для утверждения, что средняя длина шеи жирафов отличается от $8$ метров. Консервативная гипотеза отклоняется в пользу альтернативной.
\end{itemize}

## Test-score: два эквивалентных подхода

\begin{itemize}
    \item Ранее мы сравнивали наблюдаемое значение (например, $\bar{x}$ или $\tilde{p}$) с границей принятия решения $K$ в исходных единицах измерения.
    \item Альтернативный подход: преобразовать и наблюдаемое значение, и границу решения в стандартизованную шкалу.
    \item \textbf{Ключевая идея}: стандартизация — это монотонное преобразование, которое сохраняет отношения "больше/меньше" между числами.
    \item Тип score зависит от распределения:
    \begin{itemize}
        \item $z_{\text{score}}$ — когда используем стандартное нормальное распределение (тестирование математических ожиданий при известной дисперсии или тест долей признаков)
        \item $t_{\text{score}}$ — когда используем $t$-распределение (неизвестная дисперсия)
    \end{itemize}
    \item Если наблюдаемое значение $> K$ в исходных единицах, то $\text{score} > \text{критическое значение}$ в стандартизованной шкале.
    \item Если наблюдаемое значение $< K$ в исходных единицах, то $\text{score} < \text{критическое значение}$ в стандартизованной шкале.
\end{itemize}

## Test-score: визуализация преобразования
### $z$-score, правосторонний тест

\begin{center}
\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{../files/zscore_dual_axis_map.pdf}
\end{center}

## Test-score: визуализация преобразования
### $z$-score, левосторонний тест

\begin{center}
\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{../files/zscore_dual_axis_map_left.pdf}
\end{center}

## Test-score: визуализация преобразования
### $t$-score, правосторонний тест

\begin{center}
\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{../files/tscore_dual_axis_map.pdf}
\end{center}

## Test-score: визуализация преобразования
### $t$-score, левосторонний тест

\begin{center}
\includegraphics[width=\textwidth,height=0.82\textheight,keepaspectratio]{../files/tscore_dual_axis_map_left.pdf}
\end{center}

## Test-score: преимущества подхода

\begin{itemize}
    \item \textbf{Универсальность}: одна и та же критическая точка ($z_{\alpha}$ или $t_{df, \alpha}$) используется для всех тестов с соответствующим распределением.
    \item \textbf{Удобство}: не нужно вычислять границу решения $K$ для каждого конкретного случая.
    \item \textbf{Эквивалентность}: оба подхода (сравнение в исходных единицах и сравнение score) дают одинаковый результат, так как стандартизация — монотонное преобразование.
    \item \textbf{Гибкость}: подход работает для разных типов тестов (односторонние, двусторонние) и разных распределений.
\end{itemize}

## Три примера: то же решение через score

\begin{itemize}
    \item Пример 1, левосторонний: $z_{\text{score}} = \frac{2.8 - 20}{0.4/\sqrt{20}} \approx -192.3 < -1.645$. Отклоняем $H_0$, как и при $\bar{x} = 2.8 < 19.853$.
    \item Пример 2, правосторонний: $z_{\text{score}} = \frac{2.8 - 0.5}{0.1/\sqrt{20}} \approx 102.9 > 1.645$. Отклоняем $H_0$, как и при $\bar{x} = 2.8 > 0.537$.
    \item Пример 3, двусторонний: $z_{\text{score}} = \frac{7.2 - 8}{2.5/\sqrt{50}} \approx -2.26$, и $|z_{\text{score}}| > 1.96$. Отклоняем $H_0$, как и при $\bar{x} = 7.2 < 7.31$.
\end{itemize}

## Гипотезы о доле бинарного признака
### Иначе: о вероятности успеха в схеме Бернулли

Напоминание о выборочной доле
\begin{itemize}
\item Введём $Y$ — случайную величину, показывающую количество положительных ответов в выборке, она имеет биномиальное распределение с $E[Y] = np$ и $Var[Y] = np(1-p)$.
\item Тогда $\hat{p} = \frac{Y}{n}$ — случайная величина, называемая \textit{выборочной долей} и показывающая долю положительных ответов к размеру выборки.
\item Её свойства можно вывести из $Y$, а именно: $E[\hat{p}] = p$, $Var[\hat{p}] = \frac{p(1-p)}{n}$.
\item Как следствие ИТМЛ, если $n>30$, то:
$$
   \hat{p} \sim \mathcal{N}\left(p, \frac{p(1-p)}{n} \right), \; \text { или } \frac{\hat{p} - p}{\sqrt{\frac{p(1-p)}{n}}} \sim \mathcal{N}(0,1)
$$
\end{itemize}

## Гипотезы о доле бинарного признака
### Пример 4: правосторонний тест
Компания запустила новую телевизионную рекламную кампанию и хочет проверить, выше ли уровень узнаваемости бренда, чем было исторически ранее ($40\%$).
\begin{itemize}
  \item Выборка: $n = 200$ опрошенных клиентов
  \item Реализация выборочной доли: $\tilde{p} = 0.45$ ($45\%$ узнали бренд)
\end{itemize}
Гипотезы:
\begin{itemize}
  \item $H_0: p = 0.40$ (новая кампания не более эффективна)
  \item $H_1: p > 0.40$ (новая кампания увеличивает узнаваемость бренда)
\end{itemize}

## Гипотезы о доле бинарного признака
### Правосторонний тест

Для тестирования $H_0: p = p_0$ против $H_1: p > p_0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}, когда мы безраздельно верим в то, что она верна: 
    \begin{equation*}
    \colorbox{red!20}{$\hat{p} \sim \mathcal{N} \left( p_0, \frac{p_0(1-p_0)}{n} \right)$}
    \end{equation*}
\end{itemize}

## Гипотезы о доле бинарного признака
### Критическая область: откуда берётся формула

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/h0_prop_right_critical_region.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P_{H_0} \left( \hat{p} > K \right) = \alpha
$
}
\end{center}

## Гипотезы о доле бинарного признака
### Критическая область на шкале $Z$

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/z_right_critical.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$Z$} > \colorbox{blue!20}{$z_{\alpha}$} \right) = \alpha
$
}
\end{center}

## Гипотезы о доле бинарного признака
### Правосторонний тест

\begin{itemize}
    \item Преобразование к стандартному нормальному распределению:
    $$
        P_{H_0}(\hat{p} > K) = P_{H_0}\left(\colorbox{red!20}{$\frac{\hat{p} - p_0}{\sqrt{\frac{p_0(1-p_0)}{n}}}$} > \colorbox{blue!20}{$\frac{K - p_0}{\sqrt{\frac{p_0(1-p_0)}{n}}}$} \right) = P\left(\colorbox{red!20}{$Z$} > \colorbox{blue!20}{$z_{\alpha}$}\right)
    $$

    \item Восстановление границы отклоняющей области:
    $$
    \colorbox{blue!20}{$K$} = p_0 + z_{\alpha}\sqrt{\frac{p_0(1-p_0)}{n}}
    $$
    или через score:
    $$
    z_{\text{score}} = \frac{\tilde{p} - p_0}{\sqrt{\dfrac{p_0(1-p_0)}{n}}}
    $$

    \item Правило принятия решения: Отклонить $H_0$, если $\tilde{p} > K$, или если $z_{\text{score}} > z_{\alpha}$
\end{itemize}

## Гипотезы о доле бинарного признака
### Пример 4: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: p = 0.40$ против $H_1: p > 0.40$ (правосторонний тест)
    
    \item \textbf{Данные}: $p_0 = 0.40$, $n = 200$, $\tilde{p} = 0.45$, $\alpha = 0.05$
    
    \item \textbf{Критическая область}: $z_{0.05} = 1.645$
    $$
    K = 0.40 + 1.645 \cdot \sqrt{\frac{0.40 \cdot 0.60}{200}} \approx 0.457
    $$
    
    \item \textbf{Решение}: $\tilde{p} = 0.45 < K = 0.457$, поэтому не отклоняем $H_0$.

    \item \textbf{Через score}: $z_{\text{score}} = \frac{0.45 - 0.40}{\sqrt{0.40 \cdot 0.60 / 200}} \approx 1.44 < 1.645$, поэтому тоже не отклоняем $H_0$.
    
    \item \textbf{Вывод}: Результаты тестирования не предоставляют достаточных статистически значимых оснований для отклонения нулевой гипотезы. Нет достаточных оснований утверждать, что новая рекламная кампания увеличила узнаваемость бренда выше 40\%.
\end{itemize}

## Гипотезы о математическом ожидании при неизвестной дисперсии

Предположения:
\begin{enumerate}
    \item Случайная выборка $\mathcal{X} = \{X_1, \ldots, X_n\}$ из неизвестного распределения с $\mu \equiv E[X_i]$, и $\sigma^2 \equiv \text{Var }[X_i]$,
    \item Истинную дисперсию считаем неизвестной,
    \item Либо: большая выборка ($n > 30$), либо исследуемый случайный процесс имеет нормальное распределение
\end{enumerate}

## Гипотезы о математическом ожидании при неизвестной дисперсии
### Пример 5: левосторонний тест

Производственная компания внедрила новый производственный процесс и хочет проверить, уменьшилось ли среднее время производства детали относительно целевого значения 30 минут. Более быстрое производство указывало бы на успешное внедрение новой системы.
\begin{itemize}
    \item Исследуемая случайная величина: $X$ — время производства. Дисперсия $X$ неизвестна.
  \item Предполагается, что времена производства следуют нормальному распределению.
\end{itemize}
Данные:
\begin{itemize}
  \item Выборка: $n = 16$ различных произведенных деталей
  \item Выборочное среднее: $\bar{x} = 27.5$ минут
  \item Выборочное стандартное отклонение: $s = 5$ минут
\end{itemize}
Гипотезы:
\begin{itemize}
  \item $H_0: \mu = 30$
  \item $H_1: \mu < 30$
\end{itemize}

## Гипотезы о математическом ожидании при неизвестной дисперсии
### Левосторонний тест

Для тестирования $H_0: E[X] = \mu = \mu_0$ против $H_1: E[X] = \mu < \mu_0$:

\begin{itemize}
    \item \textit{Распределение при нулевой гипотезе}, когда мы безраздельно верим в то, что она верна:
    \begin{equation*}
    \colorbox{red!20}{$\bar{X} \sim \mathcal{N} \left( \mu_0, \frac{\sigma^2}{n} \right), \; \; \frac{\bar{X} - \mu_0}{\frac{S}{\sqrt{n}}} \sim t_{n-1 \; df}$}
    \end{equation*}
\end{itemize}

## Гипотезы о математическом ожидании при неизвестной дисперсии
### Критическая область: откуда берётся формула

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/h0_t_left_critical_region.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P_{H_0} \left( \bar{X} < K \right) = \alpha
$
}
\end{center}

## Гипотезы о математическом ожидании при неизвестной дисперсии
### Критическая область на шкале $t$

\begin{center}
\includegraphics[width=0.82\textwidth]{../files/t_left_critical.pdf}
\end{center}

\vspace{0.4em}
\begin{center}
{\Large
$
\displaystyle
P\left( \colorbox{red!20}{$t$} < \colorbox{green!20}{$-t_{(n-1,\alpha)}$} \right) = \alpha
$
}
\end{center}

## Гипотезы о математическом ожидании при неизвестной дисперсии
### Левосторонний тест

\begin{itemize}
    \item Преобразование к $t$-распределению:
    $$
    P_{H_0}(\bar{X} < K) = P_{H_0}\left(\colorbox{red!20}{$\frac{\bar{X} - \mu_0}{\frac{S}{\sqrt{n}}}$}
    < \colorbox{green!20}{$\frac{K - \mu_0}{\frac{S}{\sqrt{n}}}$} \right) = P\left(\colorbox{red!20}{$t$} < \colorbox{green!20}{$-t_{(n-1, \alpha)}$}\right)
    $$

    \item Восстановление границы отклоняющей области:
    $$
        \colorbox{green!20}{$K$} = \mu_0 - t_{(n-1, \alpha)}\frac{S}{\sqrt{n}}
    $$
    или через score:
    $$
    t_{\text{score}} = \frac{\bar{x} - \mu_0}{s/\sqrt{n}}
    $$

    \item Правило принятия решения: Отклонить $H_0$, если $\bar{x} < K$, или если $t_{\text{score}} < -t_{(n-1,\alpha)}$
\end{itemize}

## Гипотезы о математическом ожидании при неизвестной дисперсии
### Пример 5: решение

\begin{itemize}
    \item \textbf{Гипотезы}: $H_0: \mu = 30$ против $H_1: \mu < 30$ (левосторонний тест)
    
    \item \textbf{Данные}: $\mu_0 = 30$, $s = 5$, $n = 16$, $\bar{x} = 27.5$, $\alpha = 0.05$
    
    \item \textbf{Критическая область}: $t_{15, 0.05} = 1.753$
    $$
    K = 30 - 1.753 \cdot \frac{5}{\sqrt{16}} = 27.81
    $$
    
    \item \textbf{Решение}: $\bar{x} = 27.5 < K = 27.81$, поэтому отклоняем $H_0$.

    \item \textbf{Через score}: $t_{\text{score}} = \frac{27.5 - 30}{5/\sqrt{16}} = -2 < -1.753$, поэтому тоже отклоняем $H_0$.
    
    \item \textbf{Вывод}: Имеются достаточно статистически значимые основания для утверждения, что новый производственный процесс уменьшил среднее время производства детали относительно целевых 30 минут. Консервативная гипотеза отклоняется в пользу альтернативной.
\end{itemize}
