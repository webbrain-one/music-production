![Image of mixing in stereo](https://hostr.co/file/KibZkoHqIUkJ/blog_studio_basics_mixing_stereo_hero.jpg)

>_Piensa en el sonido como algo tridimensional:_
>1. _Altura = Cobertura de frecuencia (Timbre/Armónicos)_
>2. _Anchura = Campo estéreo y Panorámica (Panning)_
>3. _Profundidad = Volumen/Amplitud y Ambiente_

# Usa [generadores](#generators) para producir sonido a partir de:
* [Audio Raw/Bruto](#raw-audio)
* [Gestores de Samples](#sample-managers)
* [Samplers](#samplers)
* [Romplers](#romplers)
* [Reproductores Multi-Sample](#multi-sample-players)
* [Sintetizadores](#synthesizers)
* [Midi y Utilidades](#midi-and-utilities)

# Usa [efectos](#effects) para:
* [Analizar el sonido](#analyze-the-sound)
* [Filtrar lo innecesario](#filter-out-the-junk)
* [Hacer correcciones](#make-corrections)
* [Equilibrar la dinámica](#balance-the-dynamics)
* [Realzar las partes buenas al gusto](#enhance-the-good-parts-to-taste)

## Analizar el sonido
![Image of a spectrum analyzer](https://hostr.co/file/NNbPRVs7K0FK/voxengo.jpg)
>_Determina dónde, cómo y por qué debe situarse en la mezcla._
* [Analizador de Espectro](#spectrum-analyzer)
* [Imager Estéreo](#stereo-imager)
* [Medidor de Loudness](#loudness-meter)
* [Osciloscopio](#oscilloscope)
* [Vectorscopio](#vectorscope)

## Filtrar lo innecesario
![Image of Fruity Param EQ2](https://hostr.co/file/a7BSCMEHMAIR/parameq2.png)
>_Elimina lo que no quieres (o no puedes) oír. Controla picos resonantes / frecuencias desagradables. Deja espacio para otros sonidos para que no choquen ni saturen la mezcla._
* [Ecualizador](#equalizer) - _controla el volumen de frecuencias distribuidas_
  * Mid EQ - _en el centro de una imagen estéreo (mono)_
  * Side EQ - _en los lados del campo estéreo. elimina problemas de fase mediante un filtro paso alto (high-pass)_
  * EQ Regular vs Fase Lineal - _"El EQ de fase lineal es esencialmente un EQ 'quirúrgico' de alta precisión. Los EQ regulares tienen un desplazamiento de fase entre las diferentes bandas"_
* [Filtro](#filter) - _una forma de EQ preestablecida con un control más limitado y enfocado_
* [Filtro de Ruido](#noise-filter) - _puede crear perfiles de ruido y restar el ruido de la señal. algunos plugins como ReaFIR pueden hacerlo en tiempo real_

## Hacer correcciones
![Image of FL Studio's Edison](https://hostr.co/file/TVgiClfdKHOn/FL64_Xpr5ErVrly.png)
>_Fade in/out. Declick in/out. Normalizar. Eliminar ruido. Blur._
* Editores de Audio - _manipular archivos de audio_
  * Corrección de Pitch (Melodyne, Newtone) - _corregir voces desafinadas_

## Equilibrar la dinámica
![Image of a compressor](https://hostr.co/file/1hDVQgRTfTNN/comp.png)
>_Controla transitorios, picos repentinos y cualquier cosa relacionada con el volumen._
* [Compresor](#compressor) - _control de volumen automatizado activado por el volumen de cualquier frecuencia que entre en él_
* [Compresor Multibanda](#multiband-compressor) - _control de volumen automatizado por banda activado por el volumen de las frecuencias en esa banda_
* [De-Esser](#de-esser) - _elimina la prominencia excesiva de consonantes sibilantes, como los sonidos representados normalmente en español por la "s", "z", "ch", "j" y "sh". esencialmente un compresor con una banda en la región alta del espectro de frecuencia_
* [Limitador](#limiter) - _un compresor con un ajuste de ratio infinito. el sonido no puede superar el umbral/techo establecido_
* [Soft Clipper](#soft-clipper) - _similar a un limitador pero bloquea el sonido con una curva más suave minimizando la distorsión. los picos se redondean en lugar de quedar cuadrados como una pared de ladrillos_
* [Procesador de Transitorios](#transient-processor) - _controla el volumen de los transitorios de sonidos muy cortos como samples de batería. puede comprimir o expandir para hacer que una batería suene con más pegada o más llena_
* [Expansor](#expander) - _un compresor inverso. expande el volumen cuando el sonido alcanza el umbral establecido_
* [Puerta de Ruido (Noise Gate](#noise-gate) - _permite que el sonido pase solo si su volumen supera el umbral establecido_
* [EQ Dinámico](#dynamic-eq) - _compresor multibanda con side-chain_
* [Herramientas de Envolvente de Volumen/LFO](#volume-envelope-or-lfo-tools) - _utilizadas para sidechaining y propósitos creativos_

## Realzar las partes buenas al gusto
![Image of Fruity Reverb 2](https://hostr.co/file/RqAXi93j2QEj/reverb2.png)
>_Aporta espacialidad, brillo, artefactos interesantes, armonías, modulación y procesamiento para enriquecer el sonido._
* [Delay](#delay) - _aporta características de eco_
* [Reverb](#reverb) - _simula un espacio ambiental_
* [Distorsión/Overdrive](#distortion) - _cuadra la señal_
* [Saturación](#saturation) - _introduce un conjunto sutil de armónicos para dar calidez y presencia. saturar para aumentar el volumen percibido_
* [Armonizador](#harmonizer) - _genera quintas perfectas_
* [Exciter](#exciter) - _compresor MB, EQ, saturador preestablecido y probablemente un par de cosas más en uno, destinado a dar brillo a tu sonido_
* [Chorus](#chorus) - _"ocurre cuando sonidos individuales con aproximadamente el mismo tiempo y tonos muy similares convergen y se perciben como uno"_
* [Flanger](#flanger) - _"el flanging es un efecto de audio producido al mezclar dos señales idénticas, una señal retrasada por un periodo pequeño y que cambia gradualmente, usualmente menor a 20 milisegundos"_
* [Phaser](#phaser) - _"un phaser es un procesador de sonido electrónico utilizado para filtrar una señal creando una serie de picos y valles en el espectro de frecuencia. la posición de los picos y valles de la onda afectada suele modularse para que varíen con el tiempo, creando un efecto de barrido"_
* [Hyper/Dimension](#hyper-dimension) -_"Hyper/Dimension es un efecto dual que combina un unísono simulado (pero eficiente para la CPU) con cuatro líneas de delay sutilmente moduladas" (SerumFX)_ 
* [Glitcher](#glitcher) - _tartamudeos simulados, artefactos, fallos de transitorios_
* [Granulizador](#granulizer) - _"la síntesis granular divide una muestra de onda en muchas piezas pequeñas (granos) que se loopean/reproducen según la configuración del generador. la longitud y el espaciado de los granos también pueden alterarse para lograr diferentes efectos tonales"_
* [Bitcrusher](#bitcrusher) - _"un efecto de audio digital lo-fi (baja fidelidad) que produce distorsión mediante la reducción de la resolución o el ancho de banda de los datos de audio digital. el ruido de cuantización resultante puede producir una impresión de sonido 'más cálido' o estridente, dependiendo de la cantidad de reducción"_
* [Stereo Shaper/Enhancer](#stereo-shaper) - _controla la espacialidad y anchura de un sonido. puede introducir el efecto Haas_
* [Autopan](#autopan) - panorámica automodulada usando patrones preestablecidos_
* [Autofilter](#autofilter) - filtrado automodulado usando patrones preestablecidos_
* [Pitch Shifter](#pitch-shifter) - _baja o sube el tono original de un sonido_
* [Formant Shifter](#formant-shifter) - _"los formantes son las frecuencias armónicas que ocurren en la voz humana. definen el timbre y alteran la percepción de cómo se ha interpretado una voz (más desde el diafragma que desde la garganta, por ejemplo). el desplazamiento de formantes no afecta el tono ni el tiempo de un segmento"_
* [Autotune](#autotune) - _ajusta automáticamente la afinación de voces/sonidos a la nota más cercana de una escala seleccionada_
* [Vocoder](#vocoder) - _"sintetiza un modulador (usualmente una voz) en el canal izquierdo de una pista estéreo con una onda portadora en el canal derecho para producir una versión modificada del canal izquierdo"_
* [Otros/Multi-FX](#other-or-multifx)
  * Moduladores de Tiempo/Pitch/Volumen - _Gross Beat, Half-time_
  * Vinyl Crackler - _hace que tu sonido sea más lo-fi y vintage_
  * Cambiador de Voz - _¿un tipo de desplazador de formantes? aún no he encontrado VSTs pero sería genial investigar_
  * Utilidades - _envolventes, LFO, XYZ, controladores de picos_
  
# Generadores
### Audio Raw/Bruto
> _drum kits, midi, presets, samples, loops, sfx, voces_

> [¿Cuál es la legalidad de descargar drum kits gratis?](https://www.reddit.com/r/makinghiphop/comments/akkglt/what_is_the_legality_of_downloading_drum_kits_for/ef6ods4?utm_source=share&utm_medium=web2x)
* Gratis (quizás) (siempre verifica si son pirateados / no libres de regalías)
  * [r/Drumkits](https://www.reddit.com/r/Drumkits/)
  * [r/Samples](https://www.reddit.com/r/Samples/)
  * [r/FreeSounds](https://www.reddit.com/r/FreeSounds/)
  * [r/FreeLoops](https://www.reddit.com/r/FreeLoops/)
  * [r/SFXLibraries](https://www.reddit.com/r/SFXLibraries/)
  * [drumkits de -tildae-](https://www.reddit.com/user/-tildae-/posts)
  * [Audioblocks](https://www.audioblocks.com/)
  * [Karoryfer Samples](https://www.karoryfer.com/karoryfer-samples)
  * [Freesound](https://freesound.org/)
  * [Sample Focus](https://samplefocus.com/)
  * [freeSFX](https://www.freesfx.co.uk/)
  * [Soundbible](http://soundbible.com/)
  * [PacDV SFX](https://www.pacdv.com/sounds/index.html)
  * [GRSites SFX](http://www.grsites.com/archive/sounds/)
  * [Soundjay SFX](https://www.soundjay.com/)
  * [Soundgator SFX](http://www.soundgator.com/)
  * [99sounds SFX](http://99sounds.org/free-sound-effects/)
  * [Sonidos de pájaros](https://search.macaulaylibrary.org/catalog?mediaType=a)
  * [Soundshock](https://www.soundshockaudio.com/free-downloads-main/)
  * [Echo Sound Works](https://www.echosoundworks.com/free-downloads)
  * [Bass Gorilla](https://bassgorilla.com/free-serum-presets/)
  * [Converse Sample Library](https://www.conversesamplelibrary.com/)
* De Pago/Servicios
  * [Splice Sounds](https://splice.com/features/sounds)
  * [Sounds by NI](https://sounds.com/)
  * [Noiiz](https://www.noiiz.com/)
  * [Zenhiser](http://www.zenhiser.com/)
  * [Loopcloud](https://www.loopcloud.net/)
  * [Soundsnap](https://www.soundsnap.com/)
  * [Audiomicro](https://www.audiomicro.com/)
  * [Kingsway Music Library](https://www.kingswaymusiclibrary.com/)
  * [RawBeatz](https://rawbeatz.com/)
  * [Soundoracle](https://soundoracle.net/)
  * [HipHop Drum Samples](https://hiphopdrumsamples.com/collections/cookin-soul)

### Gestores de Samples
> _indexa toda tu librería de samples y la organiza mejor. puede proporcionar acceso a un servicio de samples en la nube_
* [Organizando Tu Librería de Samples](https://www.reddit.com/r/edmproduction/comments/22c6e7/organizing_your_sound_library_extensive/)
* [ADSR Sample Manager](https://www.adsrsounds.com/product/software/adsr-sample-manager/)
* [Loopcloud Sample Manager](https://www.loopcloud.net/)
### Samplers
> _pueden cargar y reproducir archivos de audio de diferentes maneras. por ejemplo, algunos tienen ADSR, funciones de looping y módulos de FX que operan sobre el sample_
* [Grace](http://www.onesmallclue.com/plugin/grace/)
* [Nuance](http://www.newsonicarts.com/html/nuance.php)
* [TAL Sampler](https://tal-software.com/products/tal-sampler)
* [TX16Wx](https://www.tx16wx.com/)
* [Crossfade Loop Synth](https://www.expert-sleepers.co.uk/xfadelooper.html)
* [Morgana](https://www.112db.com/plugins/instruments/morgana/)
* [Serato Sample](https://serato.com/sample)
### Romplers
> _"un rompler es un instrumento musical electrónico que reproduce sonidos prefabricados basados en samples de audio. a diferencia de los samplers, los romplers no graban audio y tienen una capacidad limitada o nula para generar sonidos originales. el término rompler es un acrónimo de los términos ROM y sampler"_
* [reFX Nexus](https://refx.com/nexus/)
* [Spectrasonics Omnisphere](https://www.spectrasonics.net/products/omnisphere/)
* [Camel Audio Alchemy]
### Reproductores Multi-Sample
> _librerías de instrumentos sampleados_
### Sintetizadores
> _"un instrumento musical electrónico que genera señales de audio que pueden convertirse en sonido. los sintetizadores pueden imitar instrumentos musicales tradicionales como el piano, la flauta, voces, o sonidos naturales como las olas del mar; o generar timbres electrónicos novedosos"_
### Midi y Utilidades
> _secuenciadores de batería, arpegiadores, constructores de acordes, controladores, etc_

# Efectos
### Analizador de Espectro
### Imager Estéreo
### Medidor de Loudness
### Osciloscopio
### Vectorscopio

### Ecualizador
### Filtro
### Filtro de Ruido

### Compresor
### Compresor Multibanda
### De-Esser
### Limitador
### Soft Clipper
### Procesador de Transitorios
### Expansor
### Puerta de Ruido
### EQ Dinámico
### Herramientas de Envolvente de Volumen o LFO

### Delay
### Reverb
### Distorsión
### Saturación
### Armonizador
### Exciter
### Chorus
### Flanger
### Phaser
### Hyper-Dimension
### Glitcher
### Granulizador
### Bitcrusher
### Stereo Shaper
### Autopan
### Autofilter
### Pitch Shifter
### Formant Shifter
### Autotune
### Vocoder
### Otros o MultiFX
