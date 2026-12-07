# FilaLab

Simulador sencillo para comparar líneas de espera. Abre `index.html` en un navegador; no requiere instalar nada.

## Uso

1. Indica llegadas (λ), servicio (μ), canales y duración.
2. Pulsa **Simular y comparar los 4 modelos**.
3. Elige FIFO, LIFO, SIRO o Prioridad para ver la animación.
4. Descarga el CSV o imprime el reporte como PDF.

## Qué incluye

- Animación de la fila y los servidores.
- Comparación de clientes atendidos, espera media, servicio, tiempo total y fila máxima.
- Tiempos por cliente: llegada, inicio de servicio, espera y permanencia.
- Indicadores M/M/c: λ, μ, ρ, P₀, P₁, P₂, L, Lq, W y Wq.
- Conclusión sobre la estabilidad del sistema.

Las simulaciones usan llegadas Poisson, servicio exponencial y hasta 8 servidores. Se generan hasta 2,000 clientes por ejecución. Si ρ ≥ 1, el sistema no tiene estado estable.

## Subir a GitHub Pages

Sube `index.html` y `README.md` a la raíz de un repositorio. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y `/ (root)`, y guarda.