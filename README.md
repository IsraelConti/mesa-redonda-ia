# ⚔️ Mesa Redonda de las IA — MMHI.TEC

Programa independiente y gracioso: las IA gratuitas son caballeros tipo Lego sentados alrededor de una mesa redonda grande, como el Rey Arturo. Cada una tiene su reino, escudo, color, nombre chiquitito y globo con su % de uso.

## Qué hace
- Escribes la misión en el centro de la mesa.
- Las IA presentes votan y se reparten el trabajo hasta el 100%.
- Cada caballero recibe rol, % de misión y encargo copiable.
- Al subir su uso al límite, queda **ausente 💤** hasta que vuelva (clic para reactivarlo).
- Botón **Abrir IA** para entrar en cada servicio y pegar su encargo.
- Sesión común prevista: `panelworkflow2@gmail.com`. El login lo hace Israel manualmente en cada web; el programa **no guarda ni teclea contraseñas**.
- Exporta el plan en texto.

## Instalar / ejecutar
```bash
git clone https://github.com/IsraelConti/mesa-redonda-ia.git
cd mesa-redonda-ia
npm start
```
Abre http://localhost:4173

Sin instalar nada también funciona abriendo `index.html` en el navegador.

## Compilar / comprobar
```bash
npm run build
```

## Publicar en GitHub (IsraelConti)
```bash
gh auth login
gh repo create IsraelConti/mesa-redonda-ia --public --source=. --remote=origin --push
```

## Visual real
La página usa `assets/mesa-redonda.webp`: mesa de Arturo con caballeros Lego reales, escudos, reinos, nombres y globos % interactivos sobre la misma imagen. La misión se escribe en el pergamino central.

En Windows: doble clic en `INSTALAR.bat`.

## Visual animado (v3)
Los caballeros ya no son una imagen quieta: son figuras Lego en SVG animadas con CSS/JS.
Saltan, marchan moviendo las piernas, blanden la espada, mueven el escudo, parpadean,
al hablar dan un salto grande con la espada en alto y el ausente duerme 💤.
La mesa brilla, las runas giran, hay antorchas, estandartes y chispas mágicas.

## Visual 3D real (v4)
Three.js/WebGL: sala de piedra, mesa de Arturo y 12 caballeros Lego en 3D con yelmo, pluma, capa ondulante, escudo, espada, nombre y globo %. Saltan, marchan, blanden la espada y al repartir hablan por turnos. Arrastra para girar la cámara. Clic en un caballero = ausente 💤 / vuelve.

## Funcional v5: orden → desarrollo → descarga
- 🎤 **Micrófono** (Web Speech, es-ES, en Chrome): dicta «Haz una APK de…».
- Al pulsar **CONVOCAR Y HACERLO**, cada caballero responde en el panel
  **Desarrollo en vivo** con mensajes, % y barras de progreso, y salta hablando en 3D.
- Genera de verdad un proyecto descargable **ZIP**: app web funcionando
  (`app-web/index.html`, lista + notas guardadas) y proyecto **Android listo
  para compilar la APK** en Android Studio (`android/`, WebView), más
  `plan-mesa.txt` y `desarrollo.log`.
- Botón **DESCARGAR RESULTADO** en el panel cuando termina.
- Nota honesta: el trabajo se genera en el navegador; las IA externas se abren
  con su encargo copiado, no se les teclean contraseñas.
