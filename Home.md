Welcome to the PES-L1 wiki!
Prerequisites for understanding the material of this article are linear algebra, discrete-time signal processing, and wavelets. Orthogonal projection of a vector onto a hyperplane is the key mathematical operation used in this lecture note. Let $$\mathbf{w}_o$$ be a vector in $\mathbb{R}^{K}$. The orthogonal projection $\mathbf{w}_{\mathrm{p}o}$ of $\mathbf{w}_o$ onto the hyperplane $h = \mathbf{a}^{T}\mathbf{w} = \sum_{n=1}^{K}\mathbf{a}[n]\mathbf{w}[n]$ is given by
\begin{equation}
\mathbf{w}_{\mathrm{p}o}[n] = \mathbf{w}_{o}[n] + \frac{h - \sum_{n=1}^{K}\mathbf{a}[n]\mathbf{w}_{o}[n]}{\|\mathbf{a}\|_{2}^{2}}\mathbf{a}[n] \quad n = 1, 2, \dots, K,
\label{eq:scope}
\end{equation}
where $\mathbf{w}_{o}[n], \mathbf{w}_{\mathrm{p}o}[n]$, and $\mathbf{a}[n]$ are the $n$-th entries of the vectors $\mathbf{w}_{o}, \mathbf{w}_{\mathrm{p}o}$, and $\mathbf{a}$, respectively, and $\|\mathbf{a}\|_2$ is the  Euclidean length (norm) of the vector $\mathbf{a}$.

In this lecture note, orthogonal projections onto an upside down shaped pyramid are computed. Each face of the upside down pyramid is a wedge shaped subset of a hyperplane. Therefore, we can make an orthogonal projection onto an upside down pyramid by performing an orthogonal projection onto a face of the pyramid. 

Orthogonal projection onto a hyperplane is also routinely used in the well-known Normalized Least Mean Squares (NLMS) adaptive filtering algorithm and many online learning algorithms \cite{Sla14SMP}.