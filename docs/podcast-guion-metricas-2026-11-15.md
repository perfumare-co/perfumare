# Guion: "Métricas y planes de IA" — podcast con voz de Jeisson

**Duración estimada**: 6–7 minutos · **Voz**: Jeisson (es-CO) · **Fecha**: 15 de noviembre de 2026

---

[INTRO]

Hola, soy Jeisson. Hoy, quince de noviembre de dos mil veintiséis, les traigo un episodio especial: los números reales de nuestra operación de inteligencia artificial. No teoría — consumo medido, precios verificados hoy, y el plan para dejar todo corriendo en un servidor las veinticuatro horas. Todos los precios en pesos colombianos.

[SECCIÓN 1 — EL VIDEO]

Empecemos por qué ando revisando la competencia. Vi la presentación completa de Gemini cuatro, versión Hydrogen. Diecisiete minutos. Los titulares: dos veces y medio más rápido, cinco veces menos alucinaciones, un millón de tokens de contexto, y entre trescientos y quinientos tokens por segundo de salida. En seguridad: ochenta y uno por ciento menos extralimitación de permisos y dos punto tres veces más resistencia a la inyección de prompts. ¿Y el precio? Treinta centavos de dólar por millón de tokens de entrada. En pesos, con la TRM de hoy en tres mil trescientos dieciséis con setenta: unos novecientos noventa y cinco pesos por millón de tokens. Baratísimo. La filosofía del video, eso sí, es la que ya aplicamos: orquestar el modelo exacto para cada tarea. Nada de un modelo para todo.

[SECCIÓN 2 — Z.AI]

Ahora, nuestras métricas. El shell que me asiste corre sobre el plan Coding de Z punto A I, modelo GLM cinco punto tres. Esta semana: diecisiete por ciento del pool de cinco horas consumido, con la ventana reiniciando cada cinco horas. La cuota mensual de los conectores —búsqueda web, lector de páginas y zread— va al setenta y ocho por ciento en el plan Lite, que cuesta dieciocho dólares al mes: cincuenta y nueve mil setecientos pesos. El proxy local de visión, que habla con GLM cuatro punto seis V, registró mil treinta y cuatro peticiones y cincuenta y dos coma seis megabytes este mes. Conclusión: el plan Lite nos sigue sobrando para el uso personal. Si algún día el pool de cinco horas se satura seguido, el plan Pro son ochenta dólares mensuales —doscientos sesenta y cinco mil pesos—, pero no es el caso.

[SECCIÓN 3 — LIVEKIT Y NOVA]

Segundo sistema: Nova, la asistente telefónica de la perfumería. Nova corre sobre LiveKit Agents: escucha con Deepgram Nova tres, razona con GLM cinco punto tres Flash a través de LiteLLM, y habla con la voz Salomé, de síntesis gratuita. La llamada real ya está validada — desde la aplicación del iPhone, pasando por LiveKit Cloud, hasta el agente en el MiniMac.

Los números por minuto de conversación: transcripción, unos cuarenta y tres centavos de dólar por cada diez mil minutos... mejor dicho, cero coma cero cero cuatro tres dólares por minuto de audio — unos catorce pesos. El cerebro, entre uno y tres dólares por cada millón de tokens... traducido: unos tres mil a diez mil pesos por minuto agente. La síntesis, cero. Total del stack: entre cero coma cero cero cinco y un centavo de dólar por minuto — es decir, entre dieciséis mil y treinta y tres mil pesos por hora de llamada telefónica. Y por consulta individual, menos de tres centavos de dólar: unas diez mil pesos por pregunta resuelta. Una vendedora humana cuesta mucho más por hora — Nova se paga sola con dos o tres consultas que cierren venta.

[SECCIÓN 4 — HERMES]

Tercer sistema: Hermes, la flota de agentes de WhatsApp. Seis clientes: Camila, Milena, Nicolás, Piter, el demo, y el mío. El puente de WhatsApp, el vigilante que me notifica los mensajes directos, el worker de ingeniería inversa y el puente de Nova corriendo como demonios en el MiniMac. Todo el consumo de cerebro pasa por LiteLLM, con presupuesto de cincuenta dólares al mes por inquilino — ciento sesenta y cinco mil ochocientos treinta y cinco pesos. Ese rubro, hoy, es el más grande de toda la operación.

[SECCIÓN 5 — TOTAL Y HOSTING]

Sumemos. Plan Coding Lite: dieciocho dólares. Burbuja LiteLLM: cincuenta. Deepgram en piloto: menos de un dólar. LiveKit Cloud en plan gratuito: cero. Total: cerca de setenta dólares al mes — unos doscientos treinta mil pesos colombianos.

Y el plan de hosting. Verifiqué hoy los precios de Hostinger, con Black Friday. El que necesitamos es el KVM dos: dos núcleos, ocho gigas de RAM, cien gigas NVMe. Ocho dólares con setenta y nueve al mes en la oferta de veinticuatro meses — veintinueve mil ciento cincuenta y cuatro pesos al mes, renovando a cuarenta y nueve mil setecientos. Ahí corren el puente de WhatsApp, el puente de Nova y los agentes, sin depender de que el MiniMac esté encendido. Si quisiéramos meter también síntesis de voz local y la base vectorial, el KVM cuatro son cuarenta y tres mil pesos al mes de entrada. El año completo, con todo incluido —servidor, shell y cerebros— ronda los tres millones de pesos: doscientos cincuenta mil al mes por una operación de IA completa, voz incluida.

[CIERRE]

La jugada, resumiendo: dejar Hermes y los puentes en el KVM dos de Hostinger, mantener el plan Lite de GLM para el shell, seguir exprimiendo el TTS gratuito, y atacar la fase tres de Nova — telefonía SIP real. Cuando Gemini cuatro Hydrogen se estabilice, evaluarlo como segunda ruta del enrutador, no como reemplazo. El modelo exacto para cada tarea.

Soy Jeisson, y estos fueron nuestros números. Nos vemos en el próximo episodio.
