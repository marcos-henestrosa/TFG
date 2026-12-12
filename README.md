\documentclass{book}

\usepackage[english,spanish]{babel}
\usepackage{amsmath, amsthm,amssymb}
\usepackage{mathtools}
\usepackage[a4paper,margin=3cm]{geometry}
\usepackage{enumitem}
\usepackage{graphicx}
\usepackage{float}

\theoremstyle{definition}
\newtheorem*{definition}{Definición}
\newtheorem*{proposicion*}{Proposición}
\newtheorem*{teorema*}{Teorema}

\title{TFG}
\author{Marcos}

\begin{document}
	
	\chapter{Cadenas de Markov}\label{ch:primer capitulo}
	
	En el estudio de los modelos ocultos de Markov, es crucial el conocimiento sobre cadenas de Markov. En este primer capítulo del trabajo, nos encargaremos de repasar los aspectos fundamentales sobre ellas; concretamente, sobre las cadenas de Markov finitas en tiempo discreto. Daremos una definición y comentaremos (de manera informal) algunas propiedades y resultados importantes que serán de utilidad a lo largo del trabajo. 
	
	\section{Procesos estocásticos y procesos de Markov}
	
	Las cadenas de Markov son un caso particular de proceso estocástico. Veamos en primer lugar en qué consisten éstos.
	
	\begin{definition}
	
	Un \textbf{proceso estocástico} es una familia de variables aleatorias $\{X_{t}\}_{t \in T}$ indexada en un conjunto arbitrario y no vacío $T$.
	
	\end{definition}
	
	Los procesos estocásticos generalizan el concepto de variable aleatoria y de vector aleatorio. Una variable aleatoria se puede ver intuitivamente como un proceso estocástico donde el conjunto $T$ es unitario; y un vector aleatorio se puede ver intuitivamente como un proceso estocástico donde el conjunto $T$ es finito.
	
	Cabe destacar que no imponemos en la definición ningún tipo de restricción a las variables aleatorias. Por ejemplo, éstas pueden ser continuas, discretas, o de ninguno de los dos tipos anteriores. Tampoco imponemos ninguna restricción en el conjunto de indexación $T$. Generalmente, los elementos de $T$ representan instantes de tiempo, siendo común considerar $T \subseteq \mathbb{R}$, o particularmente $T=\mathbb{N}$. A partir de ahora, consideraremos en todo caso $T \subseteq \mathbb{R}$.
	
	Este conjunto $T$ recibe el nombre de \textbf{espacio paramétrico}. En función de si el conjunto $T$ es continuo o discreto, podemos distinguir entre \textbf{proceso en tiempo continuo} o \textbf{proceso en tiempo discreto}, respectivamente.
	
	Dado un proceso estocástico $\{X_{t}\}_{t \in T}$, daremos el nombre de \textbf{espacio de estados} y lo denotaremos con la letra $S$ al conjunto de todos los posibles valores que pueden tomar las variables aleatorias que conforman dicho proceso estocástico. Formalmente, si denotamos por $E_{X_{t}}$ al recorrido de la variable $X_{t}$, se tiene que \[
	S=\bigcup_{t \in T} E_{X_{t}}.
	\]
	
	En lo que sigue, vamos a estudiar un tipo particular de proceso estocástico de gran interés: los procesos de Markov.
	
	\begin{definition}
		
		Consideremos un proceso estocástico  $\{X_{t}\}_{t \in T}$. Sean $t_{1}, \dots, t_{n} \in T$ un conjunto finito de índices y $h>0$ tal que $t_{n} + h \in T$. Se dice entonces que se trata de un \textbf{proceso de Markov} si
		\[
		(X_{t_{n}+h} | X_{t_n},\dots,X_{t_{1}})=(X_{t_{n}+h} | X_{t_n}),
		\]
		donde en este caso nos referimos a igualdad en distribución.
			
	\end{definition}
	
	A la propiedad de definición se le conoce como \textit{propiedad de Markov}. Tomando la interpretación de $T$ como instantes de tiempo, podríamos decir que un proceso estocástico es de Markov si el comportamiento del proceso en el futuro depende solo del del estado del proceso en el presente, y no del comportamiento pasado.
	
	Además, se puede probar fácilmente que en el caso $T=\mathbb{N}$, son equivalentes:
	
	\begin{enumerate}[label=\Roman*)]
		\item  $\{X_{t}\}_{t \in \mathbb{N}}$ es un proceso de Markov.
		\item $(X_{n+1} | X_{1},\dots,X_{n})=(X_{n+1} | X_{n}) \quad \forall n \in \mathbb{N}$.
	\end{enumerate}
	
	\subsection{Un ejemplo sencillo}
	
	Antes de pasar al concepto de cadena de Markov, veamos un ejemplo sencillo de proceso de Markov para ilustrar todo lo que hemos explicado:
	
	Sea $\{Z_{s}\}_{s \in \mathbb{N}}$ el proceso estocástico tal que las variables $Z_{s}$ son i.i.d. siguiendo una distribución
	\[
	P(Z_{s}=1)=p,\quad P(Z_{s}=-1)=1-p \quad \forall s \in \mathbb{N} \text{, con } p \in [0,1].
	\]
	Sea entonces el proceso estocástico $\{X_{t}\}_{t \in \mathbb{N}}$ definido como 
	\[
	X_{t}=\sum_{s=1}^{t}{Z_{s}}.
	\]
	Este proceso recibe el nombre de \textit{paseo aleatorio simple} de parámetro $p$. Una posible interpretación del proceso es la siguiente: considere el lector una partícula situada en el punto $(0,0)$. Si $Z_{1}=1$, la partícula se desplaza al punto $(1,1)$, y si $Z_{1}=-1$, al punto $(1,-1)$. Supuesto que la partícula se encuentra en el punto $(1,1)$, ésta se desplaza a $(2,2)$ si $Z_{2}=1$ o bien a $(2,0)$ si $Z_{2}=-1$. Es decir, en cada paso $t$, la partícula se desplaza siempre hacia la derecha, y hacia arriba o hacia abajo en función del valor que haya tomado $Z_{t}$. Cada observación del proceso $\{X_{t}\}_{t \in \mathbb{N}}$ se puede interpretar como un recorrido aleatorio que comienza en el origen. 
	
	Se puede ver fácilmente que una definión equivalente de paseo aleatorio simple sería
	\[
	X_{1}=Z_{1}, \ X_{n+1}=X_{n}+Z_{n+1} \quad \forall n \geq 1.
	\]
	Usando esta definición, y teniendo en cuenta la equivalencia enunciada antes del ejemplo, se ve fácilmente que el paseo aleatorio simple cumple la propiedad de Markov.
	
	\section{Cadenas de Markov}
	
	El concepto de proceso de Markov que hemos estudiado es bastante amplio, pues $T$ puede ser cualquier subconjunto de $\mathbb{R}$, y además no hemos impuesto ninguna restricción al espacio de estados $S$. La definición de cadena de Markov la daremos precisamente estableciendo una restricción a $S$.
	
	\begin{definition}
		Sea $\{X_{t}\}_{t \in T}$ un proceso de Markov. Se dice que es una \textbf{cadena de Markov} si el conjunto de estados $S$ es finito ó infinito numerable \footnote{Cabe destacar que el concepto de cadena de Markov es bastante amplio y su definción precisa puede variar en función del libro, autor, artículo etc. De todas maneras, nosotros vamos a trabajar con un caso particular de cadenas de Markov (finitas y en tiempo discreto), por lo que no habrá ningún tipo de confusión.}.
		\end{definition}
	
	En el caso de que $S$ sea finito, hablaremos de una cadena de Markov finita. En tal caso, a los elementos del conjunto $S$ (que llamaremos los \textbf{estados} de la cadena de Markov), los denotaremos por comodidad como $S=\{s_{1},\dots,s_{m}\}$ con $m \in \mathbb{N}$. El paseo aleatorio simple es un ejemplo de cadena de Markov, pues se trata de un proceso de Markov con $S=\mathbb{Z}$ infinito numerable. Concretamente, es una cadena de Markov en tiempo discreto.
	
	\subsection{Elementos de una cadena de Markov y homogeneidad}
	
		A partir de ahora, trabajaremos únicamente con cadenas de Markov finitas y en tiempo discreto, concretamente con $T=\mathbb{N}$. Además, usaremos por comodidad la abreviatura \textit{CMFTD} para referirnos a ellas.
		
		Sea $\{X_{t}\}_{t \in \mathbb{N}}$ una CMFTD y sea $S=\{s_{1},\dots,s_{m}\}$ su conjunto de estados. Podemos definir:
		
		\begin{itemize}
			\item $\pi_{i}^{(n)}=P(X_{n}=s_{i}) \quad \forall n \geq 1, \ 1 \leq i \leq m$
			\item $p_{ij}^{(n)}=P(X_{n}=s_{j}|X_{n-1}=s_{i}) \quad \forall n \geq 2, \ \ 1 \leq i,j \leq m$
			
		\end{itemize}
		
		Así pues, el vector $\pi^{(n)}=(\pi_{1}^{(n)},\dots,\pi_{m}^{(n)})$ contiene las probabilidades de que la cadena tome cada estado en el paso $n$. Llamaremos a estos vectores \textbf{distribuciones marginales}. Concretamente, $\pi^{(1)}$ será la \textbf{distribución inicial}. Estos vectores verifican que todos sus elementos son no negativos y que la suma de todos sus elementos es exactamente 1.
		
		Por otro lado, podemos considerar la matriz $(P^{(n)})_{i,j}=p_{ij}^{(n)}$, de dimensión $m \times m$. El elemento $(i,j)$ de $P^{(n)}$ será la probabilidad de pasar al estado $s_{j}$ en el paso $n$, suponiendo que en el paso $n-1$ la cadena se encuentra en el estado $s_{i}$. Éstas son las \textbf{matrices de transición}, las cuales verifican que todos sus elementos son no negativos y que la suma de los elementos de cada fila es exactamente 1.
		
		Veamos ahora que, dado $n \in \mathbb{N}$, podemos caracterizar la distribución del vector aleatorio $(X_{1},\dots,X_{n})$ mediante $\pi^{(1)}$ y $\{P^{(2)},\dots,P^{(n)}\}$. Sean $k_{1},\dots,k_{n} \in \{1,\dots,m\}$, entonces:
		
		\begin{align*}
		P(X_1 = s_{k_1}, \dots, X_n = s_{k_n})
		&= P(X_1 = s_{k_1}) \cdot \prod_{i=2}^{n} P(X_i = s_{k_i} \mid X_1 = s_{k_1}, \dots, X_{i-1} = s_{k_{i-1}}) \\
		&= P(X_1 = s_{k_1}) \cdot \prod_{i=2}^{n} P(X_i = s_{k_i} \mid X_{i-1} = s_{k_{i-1}}) \\
		&= \pi_{k_1} \cdot \prod_{i=2}^{n} P^{(i)}_{k_{i-1}, k_i}.	
		\end{align*}
		
		Aquí hemos usado la factorización de la probabilidad conjunta como producto de probabilidades condicionadas, además de la propiedad de Markov. De esta manera, conociendo la distribución inicial y las matrices de transición, podemos conocer la probabilidad de cada secuencia finita de estados \footnote{Dados dos procesos estocásticos indexados en el mismo conjunto, $\{X_{t}\}_{t \in T}$ y $\{Y_{t}\}_{t \in T}$, se puede dar la siguiente definición: son iguales en distribución si y solo si todas las distribuciones finito-dimensionales son iguales en distribución. Esto es, $\forall t_{1},\dots,t_{n} \in T$ con $n \geq 1$, se tiene que $(X_{t_{1}},\dots,X_{t_{n}})\overset{d}{=}(X_{t_{1}},\dots,X_{t_{n}})$. En el caso de $T=\mathbb{N}$, se puede probar que, dado $\{X_{t}\}_{t \in \mathbb{N}}$, equivalen conocer todas las distribuciones finito-dimensionales y conocer todas las distribuciones del tipo $(X_{1},\dots,X_{n})$ con $n \geq 1$. De ese modo, la distribución inicial $\pi^{(1)}$ y el conjunto de matrices de transición $\{P^{(2)},P^{(3)},\dots \}$ caracterizan a la CMFTD como proceso estocástico.}.
		
		En general, las matrices de transición son diferentes entre sí. Si se verifica $P^{(n)}=P \quad \forall n \geq 2$, entonces hablaremos de una cadena de Markov \textbf{homogénea}. En tal caso, la probabilidad de pasar de un estado concreto a otro es independiente del paso en el que nos encontremos.
	\subsection{Ecuación de Chapman-Kolmogorov}
	
	Las matrices de transición contienen las probabilidades de pasar de un estado determinado a otro en un solo paso. También puede ser necesario conocer las probabilidades de pasar de un estado a otro, pero en más de un paso. Se definen entonces:
	
	\[
	p_{i,j}^{(n,n+k)}=P(X_{n+k}=s_{j}|X_{n}=s_{i}) \quad \forall k\geq 1, \ \forall n \geq 1, \ \forall 1 \leq i,j \leq m.
	\]
	
	Podemos considerar entonces las matrices $(P^{(n,n+k)})_{i,j}=P_{i,j}^{(n,n+k)}$ de dimensión $m \times m$. Nos referimos a ellas como las \textbf{matrices de transición en $k$ pasos}. Veamos ahora la ecuación de Chapman-Kolmogorov:
	
	\begin{proposicion*}[Ecuación de Champan-Kolmogorov]
		
		Dada una CMFTD  $\{X_{t}\}_{t \in \mathbb{N}}$, se tiene que:
		\[
		P^{(n,n+k)}=P^{(n+1)}\cdot \cdots \cdot P^{(n+k)} \quad \forall k \geq 1.
		\]
			
	\end{proposicion*}
	
	\begin{proof}
	
	Lo probamos por inducción en $k$. Para $k=1$:
	
	\[
	(P^{(n,n+1)})_{i,j}=P(X_{n+1}=s_{j}|X_{n}=s_{i})=(P^{(n+1)})_{i,j}
	\]
	
	Simplemente hemos usado la definición de matriz de transición.
	
	Verifiquemos que se cumple para $k+1$ supuesto para $k$; es decir, supuesto que \[
	P^{(n,n+k)}=P^{(n+1)} \cdots P^{(n+k)}.
	\]
	\begin{align*}
	(P^{(n,n+k+1)})_{i,j}&=P(X_{n+k+1}=s_{j}|X_{n}=s_{i}) \\
	&=\sum_{c=1}^{m}{P(X_{n+k}=s_{c}|X_{n}=s_{i})\cdot P(X_{n+k+1}=s_{j}|X_{n+k}=s_{c})} \\
	&=\sum_{c=1}^{m}{(P^{(n+1)}\cdot \ldots \cdot P^{(n+k)})_{i,c} \cdot (P^{(n+k+1)})_{c,j}} \implies
	\end{align*}
	\[
	\implies P^{(n,n+k+1)}=(P^{(n+1)}\cdot \ldots \cdot P^{(n+k)}) \cdot P^{(n+k+1)}=P^{(n+1)}\cdot \ldots \cdot P^{(n+k)} \cdot P^{(n+k+1)}.
	\]
	
	
	\end{proof}
	
	En el caso de que la cadena sea homogénea, tendremos que $P^{(n,n+k)}=P^{k} \ \forall k \geq 1$. Es decir, en tal caso la probabilidad de pasar del estado $s_{i}$ al estado $s_{j}$ en exactamente $k$ pasos, es independiente del paso en el que se empiece, y será además el elemento $(i,j)$ de la matriz $P^{k}$. En lo que sigue, vamos a trabajar solo con CMFTD homogéneas (en caso contrario se mencionará). De esa manera, hablaremos de forma unívoca de la matriz de transición $P$ de la cadena.
	
	Antes de estudiar los conceptos de alcanzabilidad y reducibilidad que veremos a continuación, veamos un par de fórmulas importantes relativas a las distribuciones marginales. Es evidente que $\pi_{i}^{(n)}=\sum_{j=1}^{m}{\pi_{j}^{(n-1)} \cdot P_{j,i}}$. De aquí se obtiene la siguiente ecuación:
		
		\begin{equation}
			\pi^{(n)}=\pi^{(n-1)} \cdot P
		\end{equation}
	
	Como consecuencia, se tiene además que:
	
	\begin{equation}
	\pi^{(n)}=\pi^{(1)} \cdot P^{n-1}
	\end{equation}
	
	Ambas ecuaciones nos serán de utilidad más adelante.
	
	\subsection{Alcanzabilidad y reducibilidad}
	
	\begin{definition}
		
	Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD con estados $S=\{s_{1},\cdots,s_{m}\}$. Sean $i,j \in \{1,\dots,m\}$ con $i \neq j$. Se dice que $s_{j}$ es \textbf{alcanzable} desde $s_{i}$ si y solo si $\exists n \in \mathbb{N} : (P^{n})_{i,j} > 0$ y lo denotaremos como $s_{i} \to s_{j}$. Asumiremos además que, dado $i \in \{1,\dots,m\}$, el estado $s_{i}$ es siempre alcanzable desde $s_{i}$, es decir, $s_{i} \to s_{i}$.

		\end{definition}
		
	\begin{definition}
		
	Sean $i,j \in \{1,\dots,m\}$. Diremos que $s_{i}$ \textbf{se comunica} con $s_{j}$ si y solo si $s_{i} \to s_{j}$ y además $s_{j} \to s_{i}$. La comunicación entre $s_{i}$ y $s_{j}$ la denotaremos como $s_{i} \leftrightarrow s_{j}$.
	\end{definition}
	
	Se puede comprobar fácilmente que ``$\leftrightarrow"$ es una relación de equivalencia en el conjunto de estados $S$. De esa manera, ``$\leftrightarrow"$ induce una partición de $S$ en clases de equivalencia, a las cuales nos referiremos como \textbf{clases de comunicación}. Podemos distinguir entre dos tipos: una clase será \textbf{cerrada} si no existe ningún estado fuera de la clase que sea alcanzable desde un estado que pertenece a la clase. En caso contrario, la clase será \textbf{abierta}. Cabe mencionar que, dada una CMFTD, debe haber al menos una clase de comunicación cerrada. Veamos una justificación (informal) de esto último:
	
	Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD con conjunto de estados $S=\{s_{1},\cdots,s_{m}\}$ y $n$ clases de comunicación $C_{1},\dots,C_{n} \subseteq S$, con $ n \leq m$. Supongamos que todas son abiertas. Al ser $C_{1}$ abierta, entonces existe un estado $c_{2} \in S-C_{1}$ que es alcanzable desde algún estado de $C_{1}$. Podemos suponer que $c_{2} \in C_{2}$. Se puede ver fácilmente que entonces todos los estados de $C_{2}$ son alcanzables desde todos los estados de $C_{1}$. Por otro lado, la clase $C_{2}$ es también abierta, por lo que algún estado $c_{3} \in S-C_{2}$ será alcanzable desde algún estado de $C_{2}$. Si $c_{3}\in C_{1}$, llegamos a una contradicción, porque entonces existe un estado en $C_{1}$ que es alcanzable desde un estado de $C_{2}$, lo cual implica que todos los estados de $C_{1}$ son alcanzables desde todos los estados de $C_{2}$, y como consecuencia los estados de $C_{1}$ y $C_{2}$ se comunican entre sí. Esto último contradice que haya $n$ clases de comunicación, por lo que necesariamente $c_{3} \in S-C_{1}-C_{2}$. Podemos suponer que $c_{3} \in C_{3}$. Reiterando este razonamiento, podemos llegar a lo siguiente: existe algún estado $c_{n+1} \in S-C_{n}$ que es alcanzable desde algún estado de $C_{n}$. Sin embargo, el hecho de que $c_{n+1} \in C_{i}$ con $i \in \{1,\dots n-1\}$ implicaría que los estados de $C_{i}$ y $C_{n}$ se comunicarían entre sí y esto contradiría que hubiera $n$ clases de comunicación. De esa manera, necesariamente $c_{n+1} \in S-C_{1}-C_{2}-\ldots -C_{n}$. Esta contradicción final concluye la justificación de que no todas las clases de comunicación pueden ser abiertas.
	
	Una expliación intuitiva sobre la diferencia entre clase abierta o cerrada es la siguente: si la cadena se encuentra en una clase abierta, en algún momento saldrá de ella y no volverá nunca más. Si la cadena se encuentra en una clase cerrada, permanecerá en ella siempre.
	
	\begin{definition}
		
		Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD con estados $S=\{s_{1},\cdots,s_{m}\}$. Se dice que es \textbf{irreducible} si solo posee una cadena de comunicación, o equivalentemente, si todos los estados se comunican entre sí.
		
	\end{definition}
	
	Evidentemente, una cadena puede poseer más de una clase de comunicación cerrada. En el caso de que posea una única clase de comunicación cerrada, se dice entonces que la cadena es \textbf{unicadenal}. 
	
	Por último, diremos que un estado $s_{i} \in S$ es \textbf{absorbente} si $P_{i,i}=1$, o equivalentemente, si su clase de comunicación está formada solo por él y además es cerrada.
	
	\subsection{Recuerrencia}
	
	Dados dos estados $s_{i},s_{j} \in S$, podemos definir las siguientes cantidades:
	\[
	f^{(n)}_{i,j}=P(X_{1}\neq s_{j},\dots, X_{n-1}\neq s_{j}, X_{n}=s_{j}| X_{1}=s_{i}) \quad \forall n \geq 1.
	\]
	Es decir, $f^{(n)}_{i,j}$ es la probabilidad alcanzar el estado $s_{j}$ desde $s_{i}$ en exactamente $n$ y pasos, y no antes. Definiremos además la \textbf{probabilidad de alcance} de $s_{j}$ desde $s_{i}$ como
	
	\[
	f_{i,j}=P\left(\bigcup_{n=2}^{+\infty}({X_{n}=s_{j})}|X_{1}=s_{i}\right).
	\]
	
	\[
	\text{Se puede ver fácilmente que }
	f_{i,j}=\sum_{k=1}^{+\infty}{f^{(k)}_{i,j}}.
	\]
	
	Un estado $s_{i} \in S$ se dirá \textbf{recurrente} si $f_{i,i}=1$. Por lo tanto, si la cadena se encuentra en un estado recurrente, volverá a ese estado en un número finito de pasos de forma casi segura (es decir, con probabilidad $1$). 
	
	\subsection{Periodicidad}
	
	Otra característica clave a parte de la reducibilidad y de la recurrencia, y que será de gran interés a la hora de estudiar distribuciones límite, es la periodcidad. 
	
	\begin{definition}
		
		Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD con estados $S=\{s_{1},\cdots,s_{m}\}$ y sea $s_{i} \in S$. Se define el \textbf{periodo} del estado $s_{i}$ como 
		\[
		d(i)=mcd\{n \in \mathbb{N} : (P^{n})_{i,i} > 0\}.
		\]
		En el caso de que el conjunto $\{n \in \mathbb{N} : (P^{n})_{i,i} > 0\}$ sea vacío, diremos que su periodo es $d(i)=\infty$.
		
	\end{definition}
	
	\begin{definition}
		
		Un estado $s_{i} \in S$ se dice entonces \textbf{periódico} si $1<d(i)<\infty$.
	\end{definition}
	
	El conjunto $\{n \in \mathbb{N} : (P^{n})_{i,i} > 0\}$ contiene todas las cantidades de pasos en los que la cadena puede volver al estado $s_{i}$ partiendo del mismo estado $s_{i}$.
	
	\begin{definition}
		
		Una CMFTD  $\{X_t\}_{t \in \mathbb{N}}$ es \textbf{periódica} si existe al menos un estado que es recurrente y periódico.
			
	\end{definition}

	\subsection{Distribuciones estacionarias}
	
	En el estudio de las cadenas de Markov, tiene un gran interés el estudio de las distribuciones marginales $\pi^{(n)}$. Concretamente, dada una CMFTD, deseamos establecer condiciones bajo las cuales la sucesión de distribuciones marginales $\pi^{(n)}$ converge a una determinada distribución límite cuando $n \to +\infty$. En el último apartado comentaremos algunos resultados importantes al respecto. Sin embargo, antes hay que introducir un concepto nuevo:
	
	\begin{definition}
		Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD con matriz de transición $P \in \mathcal{M}_{m}(\mathbb{R})$. Sea $\tilde{\pi}$ un vector real con m componentes tal que:
		\begin{itemize}
			\item $\tilde{\pi}_{i} \in [0,1] \ \forall i \in \{1,\dots,m\}$
			\item $\sum_{i=1}^{m}{\tilde{\pi}_{i}} = 1$
		\end{itemize}
		Se dice que $\tilde{\pi}$ es una \textbf{distribución estacionaria} si $\tilde{\pi}\cdot P=\tilde{\pi}$.
		
	\end{definition}
	
	
	Si en una CMFTD, $\pi^{(m)}$ es estacionaria para algún $m \in \mathbb{N}$, entonces por la ecuación (1.1) se tiene que $\pi^{(k)}=\pi^{(m)} \ \forall k \geq m$. Cabe mencionar también que, si la sucesión $\pi^{(n)}$ converge a una cierta distribución límite cuando $n\to +\infty$, necesariamente esa distribución límite debe ser estacionaria \footnote{Por si cabe alguna duda, estamos considerando la convergencia euclídea en $\mathbb{R}^{m}$.}. Veamos esto último:
	\[
	\text{Supongamos} \lim_{n \to +\infty}{\pi^{(n)}}=\tilde{\pi}. \ \text{Entonces} 
	\]
	\[
	\tilde{\pi}=\lim_{n \to +\infty}{\pi^{(n)}}=\lim_{n \to +\infty}{\pi^{(n+1)}}=\lim_{n \to +\infty}{\pi^{(n)}\cdot P}=\tilde{\pi} \cdot P
	\]
	\[
	\text{y por lo tanto} \ \tilde{\pi} \ \text{es estacionaria.}
	\]
	
	Dos resultados clave acerca de distribuciones estacionarias son los siguientes:
	
	\begin{proposicion*}
		Toda matriz de transición $P \in \mathcal{M}_{m}(\mathbb{R})$ de una CMFTD $\{X_t\}_{t \in \mathbb{N}}$ admite al menos una distribución estacionaria. Esto es, existe al menos un vector con m componentes, todas no negativas y sumando exactamente 1 de forma que $v \cdot P= v$.
	\end{proposicion*}
	
	Si el lector está interesado realizar la demostración, puede tratar de usar el Teorema del punto fijo de Brouwer, el cual afirma que $f:K \rightarrow K$ admite al menos un punto fijo siempre que $K \subseteq \mathbb{R}^{n}$ sea compacto y conexo y además $f$ sea continua. Otro resultado clave es el siguiente:
	\begin{proposicion*}
		Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD que admite dos distribuciones estacionarias $\pi_{1}, \pi_{2}$. Entonces, $\tilde{\pi}=a\cdot \pi_{1} + (1-a) \cdot \pi_{2}$ es también una distribuión estacionaria $\forall a \in [0,1]$.
	\end{proposicion*}
	
	Este último resultado se puede probar fácilmente, verificando que $\tilde{\pi}_{i} \geq 0 \forall i \in \{1,\dots,m\}$, $\sum_{i=1}^{m}{\tilde{\pi}_{i}} = 1$ y $\tilde{\pi} \cdot P=\tilde{\pi}$ siendo $P$ la matriz de transición de la CMFTD.
	
	De esa manera, podemos concluir que para una CMFTD, o bien existe una única distribución estacionaria, o bien existe una cantidad infinita no numerable de ellas. En último lugar, hablamos de \textbf{cadena de Markov estacionaria} cuando la distribución inicial $\pi^{(1)}$ es estacionaria, y por lo tanto todas las distribuciones marginales coinciden entre sí.
	
	\subsection{Un ejemplo sencillo}
	
	Dada una CMFTD $\{X_t\}_{t \in \mathbb{N}}$ con matriz de transición $P \in \mathcal{M}_{m}(\mathbb{R})$ y estados $S=\{1,\dots,m\}$, suele ser habitual reprentarla gráficamente mediante lo que se conoce como \textbf{diagrama de Markov}. Dicho diagrama consiste de un grafo $G=(S,\Gamma)$, donde $S$ es el conjunto de estados de la cadena y $\Gamma$ el conjunto de arcos dirigidos. Cada arco representa la posibilidad de transición de un estado a otro; es decir, existe un arco del estado $s_{i}$ al estado $s_{j}$ si y solo si $(P_{i,j}) > 0$ (o bien $s_{j}$ es alcanzable desde $s_{i}$).
	
	Por ejemplo, consideremos una cadena con matriz de transición 	
	\[
	P = \begin{pmatrix}
		0.5 & 0.5 & 0 & 0 \\
		0.3 & 0 & 0.7 & 0 \\
		0 & 0 & 0.8 & 0.2 \\
		0 & 0 & 0 & 1 \\
	\end{pmatrix}
	\]
	
	y distribución inicial cualquiera.
	Su diagrama de Markov sería el siguiente:
	\begin{figure}[H]
		\centering
		\includegraphics[width=0.7\textwidth]{Chapter1.1.png}
		\label{fig:markov}
	\end{figure}
	
	Analicemos en primer lugar la reducibilidad de esta cadena. Podemos distinguir, simplemente analizando el diagrama, tres clases de comunicación: $C_{1}=\{s_{1},s_{2}\}, C_{2}=\{s_{3}\}$ y $C_{3}=\{s_{4}\}$ (pues sólo los estados $s_{1}$ y $s_{2}$ se comunican entre sí). Por lo tanto no es irreducible, pero sí es unicadenal ya que solo la clase $C_{3}$ es cerrada. 
	
	Por otro lado, la cadena no es periódica. Los periodos de los estados de esta cadena serían $d(1)=1$, $d(2)=2$, $d(3)=1$ y $d(4)=1$. El estado $s_{2}$ es por lo tanto periódico, pero no es recurrente, pues $f_{2,2}=0.3 < 1$. Esta cantidad se puede calcular usando la definición, pero también se puede deducir directamente del diagrama: si la cadena se encuentra en el estado $s_{2}$, hay dos opciones, o bien (con probabilidad $0.7$) se mueve al estado $s_{3}$ y entonces ya no vuelve nunca al estado $s_{2}$; o bien (con probabilidad $0.3$) se mueve al estado $s_{1}$ y entonces vuelve seguro al estado $s_{2}$, siendo por tanto la probabilidad de alcance de $s_{2}$ desde sí mismo $0.3$. Como la cadena no tiene ningún estado periódico y recurrente, no es periódica. El estado $s_{4}$ es absorbente, pues $P_{4,4}=1$. Una vez que la cadena toma el estado $s_{4}$, no toma otro estado diferente.
	
	En último lugar, podemos estudiar también las distribuciones estacionarias que admite esta cadena. Para ello, resolvemos el sistema $\tilde{\pi}\cdot P=\tilde{\pi}$, siendo $\tilde{\pi}=(\tilde{\pi}_{1},\tilde{\pi}_{2},\tilde{\pi}_{3},\tilde{\pi}_{4})$ siendo una distribución válida \footnote{Cuando decimos distribución válida nos referimos a que $\tilde{\pi}$ sea un vector con m componentes no negativas que sumen exactamente 1.}. Es decir, resolvemos el sistema:
	\[
	\begin{cases}
		\begin{aligned}
			0.5\tilde{\pi}_{1}+0.2\tilde{\pi}_{2} &=\tilde{\pi}_{1} \\
			0.5\tilde{\pi}_{1} &=\tilde{\pi}_{2} \\
			0.7\tilde{\pi}_{2}+0.8\tilde{\pi}_{3} &= \tilde{\pi}_{3} \\
			0.2\tilde{\pi}_{3}+1\tilde{\pi}_{4} &=\tilde{\pi}_{4}\\
			\tilde{\pi}_{1}+\tilde{\pi}_{2}+\tilde{\pi}_{3}+\tilde{\pi}_{4} &=1.
		\end{aligned}	
	\end{cases}
	\]
	
	Se puede comprobar fácilmente que la única solución de este sistema es $\tilde{\pi}=(0,0,0,1)$, siendo ésta la única distribución estacionaria admitida por la cadena.
	
	\subsection{Resultados importantes}
	Acabamos este capítulo enunciando varios resultados importantes sobre distribuciones límite.
	
	\begin{teorema*}
		Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD irreducible y aperiódica. Entonces se cumplen:
		\begin{enumerate}[label=\Roman*)]
			\item La cadena admite una única distribución estacionaria $\tilde{\pi}$.
			\item $\lim_{n \to +\infty}{\pi^{(n)}}=\tilde{\pi}$.
			\end{enumerate}
		\end{teorema*}
	
	
	Una posible interpretación de este resultado es la siguiente: consideremos una CMFTD irreducible y aperiódica con distribución inicial $\pi^{(1)}$ y matriz de transición $P\in \mathcal{M}_{m}(\mathbb{R})$. Por el teorema, $\lim_{n \to +\infty}{\pi^{(n)}}=\tilde{\pi}$ donde $\tilde{\pi}$ es la única distribución estacionaria que admite la cadena. Si sustituimos la distribución inicial $\pi^{(1)}$ por cualquier otra distribución válida $v$, la cadena resultante también será irreducible y aperiódica (pues las propiedades de reducibilidad y periodicidad dependen solo de la matriz de transición). Por el Teorema, la nueva cadena admitirá una única distribución estacionaria, que evidentemente tendrá que coincidir con $\tilde{\pi}$ (pues ambas cadenas poseen la misma matriz de transición). Además, la sucesión de distribuciones marginales de la nueva cadena también convergerá a $\tilde{\pi}$. De esa manera, decimos de manera informal, que dada una cadena irreducible y aperiódica, la sucesión de distribuciones marginales converge siempre a la única distribución estacionaria, independientemente de cuál sea la distribución inicial.
	
	El recíproco no es cierto. Por ejemplo, podemos considerar la cadena 
	\begin{figure}[h]
		\centering
		\includegraphics[width=0.3\textwidth]{Chapter1.2.png}
		\label{fig:markov2}
	\end{figure}
	
	
	
	con matriz de transición 
	\[
	P = \begin{pmatrix}
		0 & 1 \\
		0 & 1
	\end{pmatrix},
	\]
	y distribución inicial $\pi^{(1)}=(a,1-a)$ con $a \in [0,1]$. Se puede comprobar fácilmente que la cadena admite una única distribución estacionaria $\tilde{\pi}=(0,1)$ y que $\lim_{n \to +\infty}{\pi^{(n)}}=\tilde{\pi}$, (de hecho $\pi^{(n)}=\tilde{\pi} \ \forall n \geq 2$). Sin embargo, la cadena no es irreducible (hay dos clases de comunicación, $C_{1}=\{s_{1}\}$ y $C_{2}=\{s_{2}\}$).
	
	Sin embargo, la cadena sí es unicadenal (solo posee una clase de comunicación cerrada que es $C_{2}=\{s_{2}\}$). Si en el teorema que hemos enunciado previamente, sustituimos la condición de ser irreducible por la condición de ser unicadenal, el recíproco sí es cierto y por lo tanto se trata de una equivalencia. 
	
	Habíamos comentado que la cadena que aparece como ejemplo en el apartado 1.2.7 era unicadenal y aperiódica, con única distribución estacionaria $\tilde{\pi}=(0,0,0,1)$. Verifiquemos (de manera informal) que se cumple que $\lim_{n \to +\infty}{\pi^{(n)}}=\tilde{\pi}$. Para ello tomemos cualquier distribución inicial, por ejemplo $\pi^{(1)}=(0.25, 0.25, 0.25, 0.25)$ y calculemos $\pi^{(5)}$, $\pi^{(20)}$ y $\pi^{(49)}$. Para ello podemos hacer uso de la ecuación (1.2):
	
	\begin{align*}
		\pi^{(5)} &=\pi^{(1)}\cdot P^{4}=(0.07; 0.049375; 0.352125; 0.528),\\
		\pi^{(20)}&=\pi^{(1)}\cdot P^{19}\approx(0.000420; 0.000295; 0.023698; 0.975586),\\
		\pi^{(50)}&=\pi^{(1)}\cdot P^{49}\approx(0.000000; 0.000000; 0.000038; 0.999962).
	\end{align*}
	
	Efectivamente, para esta distribución inicial hay convergencia a la distribución estacionaria (debe haberla para cualquier otra distribución inicial). Para finalizar, vamos a enunciar un último resultado.
	
	\begin{teorema*}
		Sea $\{X_t\}_{t \in \mathbb{N}}$ una CMFTD irreducible con conjunto de estados $S=\{1,\dots,m\}$. Sea $f:S \rightarrow \mathbb{R}$ una aplicación cualquiera. Se cumplen entonces:
		\begin{enumerate}[label=\Roman*)]
			\item La cadena admite una única distribución estacionaria $\tilde{\pi}$.
			\item \[
			P\left( \lim_{n \to +\infty} {\frac{1}{n}\cdot \sum_{k=1}^{n}{f(X_{k})}}=\sum_{i=1}^{m}{\tilde{\pi}_{i}\cdot f(s_{i})}\right)=1.
			\]
			\end{enumerate}
		
	\end{teorema*}
	
	Si suponemos que la apliación $f$ asigna un valor a cada estado, este teorema (conocido como \textbf{Teorema ergódico)} nos afirma que, de forma casi segura, el valor medio empírico convergerá al valor medio teórico cuando $n \to +\infty$. Al igual que sucedía en el teorema anterior, si sustituimos la condición de ser irreducible por ser unicadenal, el recíproco también es cierto y por lo tanto se trata de una equivalencia.
	
	Para ver el uso de este teorema, veamos un segundo ejemplo, en este caso más práctico. Supongamos que queremos estudiar la cantidad media de luz solar que recibe una determinada planta en una ciudad cada día. Para ello clasificamos, en función del clima, los días en tres tipos: soleado, nublado y tormentoso. Podemos definir una cadena de Markov en la que cada estado se asocie con cada tipo de día, es decir:
	\begin{itemize}
		\item $s_{1}$: día soleado.
		\item $s_{2}$: día nublado.
		\item $s_{3}$: día tormentoso.
	\end{itemize}
	
	Cada instante de tiempo $t \in \mathbb{N}$ representa un día. Una posible matriz de transición, que represente la probabilidad de pasar de un tipo de clima a otro sería:
		\[
	P = \begin{pmatrix}
		0,7 & 0.2 & 0.1 \\
		0.5 & 0.3 & 0.2 \\
		0.2 & 0.3 & 0.5
	\end{pmatrix}
	\]
	
	Podemos definir también una aplicación $f:S \rightarrow \mathbb{R}$, que represente la cantidad de luz (en horas) que recibe la planta cada día, en función del clima. Por ejemplo, $f(s_{1})=10, f(s_{2})=5, f(s_{3})=1$. 
	
	Se puede ver fácilmente que esta cadena de Markov es irreducible y aperiódica. Como consecuencia, admite una única distribución estacionaria. La calculamos resolviendo el sistema $\tilde{\pi}\cdot P=\tilde{\pi}$ con $\tilde{\pi}$ una distribución válida, es decir:
		\[
	\begin{cases}
		\begin{aligned}
			0.7\tilde{\pi}_{1}+0.5\tilde{\pi}_{2}+0.2\tilde{\pi}_{3} &=\tilde{\pi}_{1} \\
			0.2\tilde{\pi}_{1}+0.3\tilde{\pi}_{2}+0.3\tilde{\pi}_{3} &=\tilde{\pi}_{2} \\
			0.1\tilde{\pi}_{2}+0.2\tilde{\pi}_{3}+0.5\tilde{\pi}_{3} &= \tilde{\pi}_{3} \\
			\tilde{\pi}_{1}+\tilde{\pi}_{2}+\tilde{\pi}_{3} &=1.
		\end{aligned}	
	\end{cases}
	\]
	De aquí se obtiene que 
	\[
	\tilde{\pi}=(\frac{29}{53}, \frac{13}{53}, \frac{11}{53}) \approx (0.547,0.245,0.208)
	\] es la distribución estacionaria de la cadena. Como consecuencia del primer teorema enunciado, sabemos que $\lim_{n \to +\infty}{\pi^{(n)}}=\tilde{\pi}$. De esa manera, a largo plazo, el $54.7\%$ de los días será soleado, el $24.5\%$ de los días nublado y el $20.8\%$ tormentoso.
	
	Supongamos ahora que durante $T$ días observamos el clima de la ciudad y obtenemos entonces una observación (finita) de esta cadena de Markov, $\{O_{1},\dots,O_{T}\}$ donde $O_{i} \in \{s_{1},s_{2},s_{3}\} \ \forall i=1,\dots,T$. La cantidad media de luz que reciba la planta en esos $T$ días será 
	\[
	\frac{1}{T}\cdot \sum_{k=1}^{T}{f(O_{k})}.
	\]
	Por otro lado, calculamos
	\[
	\sum_{i=1}^{m}{\tilde{\pi}_{i}\cdot f(s_{i})}=\frac{29}{53}\cdot 10 + \frac{13}{53} \cdot 5+ \frac {11}{53}\cdot 1=\frac{366}{53}\approx 6.91.
	\]
	El Teorema ergódico nos afirma que, de forma casi segura, 
	\[
	\frac{1}{T}\cdot \sum_{k=1}^{T}{f(O_{k})} \to \frac{366}{53} \text{ cuando } T \to +\infty.
	\]
	Es decir, a largo plazo la planta recibirá una cantidad media de luz de $6.91$ horas al día. 
	
	Supongamos que observamos el clima de la ciudad y vemos que es soleado. ¿Cuál es la probabilidad de que dentro de exactamente cuatro días este nublado? Formalmente, ¿cuánto es $P(X_{5}=s_{2}|X_{1}=s_{1})$? Basta con calcular el elemento $(1,2)$ de la matriz de $P^{4}$, pues recordemos que como consecuencia de la ecuación de Chapman-Kolmogorov, en una CMFTD homogénea todas las matrices de transición en $k$ pasos coinciden con $P^{k}$. En nuestro caso, $(P^{4})_{1,2}=0.242$.
	
	Supongamos ahora que observamos el clima de la ciudad y vemos que es tormentoso. ¿Cuál es la probabilidad de mantenernos en un clima tormentoso durante exactamente $d$ días? Formalmente, ¿cuánto es $P(X_{2}=s_{3},\dots,X_{d}=s_{3},X_{d+1}\neq s_{3}|X_{1}=s_{3})$? Esta probabilidad se puede calcular fácilmente como 
	\[
	P(X_{2}=s_{3},\dots,X_{d}=s_{3},X_{d+1}\neq s_{3}|X_{1}=s_{3})=(P_{3,3})^{d-1} \cdot (1-P_{3,3})= (0.5)^{d-1}\cdot 0.5=0.5^{d}.
	\]
	Aquí hemos usado de forma implícita la caracterización, estudiada en el apartado 1.2.1, de las distribuciones finito-dimensionales $(X_{1},\dots,X_{n})$ de una CMFTD en función de la distribución inicial y de las matrices de transición.
	
	En último lugar, también podríamos preguntarnos cuál es la cantidad esperada de días que nos mantendremos en un clima tormentoso. Para ello, podemos definir la función $g(d)=0.5^{d}$, la cual representa la probabilidad de mantenerse en un clima tormentoso durante exactamente $d$ días; así como la variable aleatoria discreta $Y$ con función masa de probabilidad $g$. La cantidad esperada de días será entonces la esperanza de esta variable aleatoria $Y$. Calculemos dicha esperanza:
	\[
	E[Y]=\sum_{d=1}^{+\infty}{d \cdot g(d)}=\sum_{d=1}^{+\infty}{d \cdot 0.5^{d}}=\frac{0.5}{1-0.5}=2.
	\]
	De esa manera, el número esperado de días tormentosos consecutivos es $2$.
	
	
	\subsection{Conclusión}
	Aquí concluye este repaso básico sobre cadenas de Markov. Otro tipo interesante de procesos estocásticos son las cadenas de Markov de orden superior. En este capítulo, realmente solo hemos estudiado cadenas de Markov de primer orden, ya que hemos supuesto que el comportamiento de la cadena en cada paso depende únicamente del comportamiento en el paso anterior. Sin embargo, esta condición puede ser demasiado restrictiva a la hora de modelizar situaciones reales. En muchos casos, el estado actual de un proceso observable puede depender no solo del paso anterior, sino de los dos, tres, o más pasos anteriores. 
	
	En el siguiente capítulo, presentaremos los modelos ocultos de Markov, y consideraremos únicamente cadenas de Markov de primer orden (concretamente, cadenas finitas, en tiempo discreto, homogéneas y de primer orden). Sin embargo, nada nos impediría trabajar también con cadenas de Markov más complejas.
	
	
	
	
	
	
	
	
	
	
	\end{document}
	
	Recordemos que en el apartado 1.2.1, vimos que dada una CMFTD con estados $S=\{s_{1},\dots,s_{m}\}$, se tenía que 
	\[
	P(X_{1} = s_{k_{1}}, \dots, X_{n} = s_{k_{n}})=\pi_{k_{1}} \cdot \prod_{i=2}^{n} P^{(i)}_{k_{i-1}, k_{i}} \quad \forall k_{1},\dots,k_{n} \in \{1,\dots,m\},
	\]
	donde $\{P^{(1)},P^{(2)},\dots\}$ eran las matrices de transición. En el caso homogéneo, se tiene
	\[
	P(X_{1} = s_{k_{1}}, \dots, X_{n} = s_{k_{n}})=\pi_{k_{1}} \cdot \prod_{i=2}^{n} P_{k_{i-1}, k_i} \quad \forall k_{1},\dots,k_{n} \in \{1,\dots,m\}.
	\]
	Usando esta igualdad, podemos calcular:
	\[
	
	\]
	
	
	
	Veamos que ``$\leftrightarrow"$ es una relación de equivalencia en el conjunto de estados $S$. La reflexividad es consecuencia de que en la definición hemos impuesto que un estado sea siempre alcanzable desde él mismo. La simetría es evidente. Para la transitividad, tomemos $i,j,k \in \{1,\dots,m\}$ tal que $s_{i} \leftrightarrow s_{j}$, $s_{j} \leftrightarrow s_{k}$. Es decir, existen $a,b,c,d \in \mathbb{N}$ tal que
	\[
	(P^{a})_{i,j}>0, (P^{b})_{j,i}>0, (P^{c})_{j,k}>0, (P^{d})_{k,j}>0.
	\]
	Entonces $s_{k}$ es alcanzable desde $s_{i}$, pues
	\[
	(P^{a+c})_{i,k}=\sum_{l=1}^{m}{(P^{a})_{i,l} \cdot (P^{c})_{l,k}} > 0 \ \text{al ser} \ (P^{a})_{i,j} \cdot (P^{c})_{j,k} > 0.
	\]
	Análogamente, $s_{i}$ también es alcanzable desde $s_{k}$ y como consecuencia $s_{i} \leftrightarrow s_{k}$.
	
	\footnote{En lo que sigue, consideraremos los vectores como vectores fila. Si aparecen como vectores columna, se indicarán con el símbolo de trasposición $'$.}
	
