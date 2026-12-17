# SPEC interno — la-senal-que-frena «La señal que frena»

- Fecha: dom 23 may 2027, 09:00 CST (Semana de sonidos 17–23 may 2027).
- Estado: agendado-con-SPEC, sin construir. Aprobado por Francisco 2026-12-15.
- Referencia interna (solo aquí, sin crédito público ni leyenda en vídeo/textos): reel https://www.instagram.com/reel/Df7I6sdljOi/ — señal alienígena sonificada, línea de hidrógeno de 1 420 MHz, imagen, primos y Doppler que sube/baja frenando. No copiar su señal ni su música: señal sintética y sonificación propias.

## Idea
Recibimos una señal sintética propia y la desciframos sonando: primero pulsos en números primos (2, 3, 5, 7, 11…), luego una imagen codificada en barrido línea a línea que se revela al escucharla, todo sobre la línea del hidrógeno (1 420 MHz) como frecuencia de referencia. Al final el tono se corre: la fuente se acerca rápido y frena, y el corrimiento Doppler cuenta la maniobra sin verla.

## Esqueleto (guía de marca §2.3)
- Gancho 0–3 s: el tono de la señal barriendo hacia arriba y cayendo al frenar + pregunta con promesa («¿Y si una señal te dijera que algo viene… y que está frenando? Te enseño cómo se lee.»).
- Desarrollo: primos como pulsos contados en pantalla; imagen en barrido que se completa fila a fila al sonar; referencia 1 420 MHz marcada en el espectro.
- Bucle abierto breve al entrar al contraste: «y al final la señal hace algo que ninguna estrella hace» — el contraste lo cumple: el corrimiento Doppler deja de subir y se aplana (frena), frente a una fuente natural que pasaría de largo con el tono cayendo.
- Código breve a mitad (1–6 líneas clave fijas, letra grande): generación de pulsos primos y corrimiento Doppler; archivo completo en el repo, enlazado en descripción.
- Logo v2 circuito dorado en cabecera; tarjeta de suscripción solo al final.
- Audio: la señal sonificada ES el audio (síntesis propia, sin muestras ajenas); no lleva tema musical CC0 encima. Crédito en textos: «Síntesis propia».
- Todo en español y métrico; 1080×1920, 30 fps, 45–48 s.

## Cifras medidas (verificadas en el WAV final)
- Corrimiento Doppler medido por FFT en el WAV contra la velocidad declarada: Δf/f = v/c (acercándose, tono más agudo; al frenar, el corrimiento tiende a cero). Velocidad inicial declarada en km/s y como fracción de c, coherente con el corrimiento medido ±1 %.
- Pulsos primos contados en el WAV (onsets) contra la secuencia declarada: deben coincidir exactos.
- Imagen decodificada desde el barrido sonificado y comparada píxel a píxel con la original: coincidencia exacta.
- Frecuencia de referencia citada: línea del hidrógeno 1 420,4 MHz (21 cm), escalada a audio audible con el factor declarado en pantalla.

## Construcción (cuando toque, en Magi)
- Python propio: síntesis de pulsos y tonos, codificación de imagen en barrido (amplitud por píxel), perfil de velocidad v(t) acercándose y frenando, mezcla y render del espectro/imagen sincronizados por muestra.
- Tests: onsets = primos declarados; imagen reconstruida = original; corrimiento medido = v/c declarado ±1 %; sin clipping (pico ≤ −1 dBFS).
- Repos: Gitea privado fpena/la-senal-que-frena y GitHub público reoxlab/la-senal-que-frena (dev por defecto, nunca push a main).
- Publicación: 5 redes sincronizadas 19:00 CST (FB Página «Reox Lab», IG, Threads, YT @reoxlab, X ≤280 caracteres) + TikTok en tanda posterior. Programar FB/YT/X el dom 25 abr 2027.
