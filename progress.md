Original prompt: usa playwright y corrige porque se ve feo varias cosas

- 2026-03-17: Inicio de iteración visual. Objetivo: usar Playwright para detectar problemas de layout y pulir la interfaz.
- TODO: añadir hooks mínimos de inspección para Playwright, capturar screenshot, corregir composición y volver a validar.
- 2026-03-17: El cliente Node del skill no es usable en sandbox por falta de paquete y conflicto con npm; se intenta fallback con Python Playwright.\n- 2026-03-17: La instalación de Python Playwright fue bloqueada por red del sandbox. Siguiente paso: solicitar instalación con permiso escalado.\n
- 2026-03-17: Se compactó el layout para escritorio, se redujo ruido visual en paneles y se añadieron hooks window.render_game_to_text / window.advanceTime para pruebas automatizadas.\n
- 2026-03-17: Usuario autorizó instalar Playwright fuera del sandbox para revisión visual con navegador.\n
- 2026-03-17: Instalados Playwright y Chromium en el workspace. Siguiente paso: correr captura visual con el cliente del skill.\n
- 2026-03-17: Playwright confirmó que el layout colapsaba demasiado pronto; se corrigió el breakpoint, se compactó la tipografía lateral y se redujo la superposición del recuadro de proceso sobre la escena.\n- 2026-03-17: Captura final revisada visualmente en output/web-game/shot-0.png con composición de tres paneles estable.\n
- 2026-03-17: Se rediseñó la escena con rayos de luz, caústicas suaves, siluetas de fondo, bruma acuática y primer plano orgánico para darle más profundidad.\n
- 2026-03-17: Playwright validó la nueva escena en output/web-game/shot-0.png; ahora tiene rayos volumétricos, caústicas, arrecife de fondo y primer plano orgánico con mejor profundidad.\n
- 2026-03-17: El arrecife se volvió más orgánico con colonias secundarias, abanicos coralinos, crestas, texturas y más pólipos, todos ligados al deterioro progresivo.\n
- 2026-03-17: Playwright validó el nuevo arrecife orgánico en output/web-game/shot-0.png; la colonia principal ahora tiene mejor silueta, detalle superficial y variedad morfológica.\n
- 2026-03-17: Se corrigió la degradación del coral para que cada colonia escale y rote desde su propia base, evitando el salto visible de los corales centrales.\n
- 2026-03-17: Se reforzó la lectura del arrecife con contornos, crestas y textura más visible para separarlo mejor del fondo.\n
- 2026-03-17: Secuencia Playwright en output/web-game-motion y output/web-game-final revisada; el coral central ya no muestra saltos bruscos al degradarse y el contorno del arrecife se lee mejor.\n
- 2026-03-17: Se añadieron siluetas nuevas inspiradas en las referencias: coral cerebro, tubos calcáreos y abanico fino tipo gorgonia, integrados al arrecife principal.\n
- 2026-03-17: Playwright validó las nuevas siluetas en output/web-game-silhouettes/shot-2.png; el arrecife ahora combina ramas principales, abanico fino, coral cerebro y tubos calcáreos.\n
