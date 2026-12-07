# Prueba práctica BadgeClaimed

Respuesta de Andres Rodriguez a la prueba práctica para Product Manager SaaS en BadgeClaimed.

- **Página interactiva:** https://andres-badgeclaimed.andres2412-st.workers.dev
- **Video:** https://youtu.be/cwcRuHHOSyc

## Qué contiene

Una sola página que responde las cuatro preguntas de la prueba, una por sección.

1. **IA en desarrollo.** La corrección de la calculadora del embudo, hecha con Claude Code sobre esta misma página.
2. **Experiencia en SaaS.** Folio, la plataforma de gestión humana de Tecolsoft, con sus decisiones de producto y resultados.
3. **Vive el producto.** El recorrido para reclamar una insignia en get.badgeclaimed.com, la fricción encontrada, dos mejoras y cómo medirlas.
4. **Salida al mercado.** A quién vender primero y cómo conseguir los primeros cinco clientes de pago.

Al final hay una sección con lo que cambié de los resultados de la IA y cómo lo verifiqué.

## Cómo se construyó

- La página se hizo con Claude Code en VS Code, iterando cambio por cambio.
- Cada cambio va en su propia rama con un pull request antes de unirse a `main`. El historial de PRs muestra cada iteración.
- Al unir a `main`, Cloudflare publica la página automáticamente.
- La carpeta `evidencias` tiene las capturas del recorrido en get.badgeclaimed.com, tomadas el 6 de diciembre de 2026.

## Verla en local

Es un solo archivo HTML, sin dependencias ni compilación. Basta con abrir `index.html` en el navegador.
