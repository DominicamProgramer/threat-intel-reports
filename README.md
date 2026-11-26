# Threat Intelligence: Campaña de Phishing "Bono Mujer / Programas Sociales" (2026)

Informe defensivo (*Cyber Threat Intelligence*) sobre el análisis de infraestructura, técnicas de ingeniería social e indicadores de compromiso (IoC) observados en una campaña regional de *phishing* dirigida a usuarios en Latinoamérica mediante señuelos de falsos subsidios y programas sociales.

> **Nota de uso defensivo:** Informe de *threat intelligence* defensivo basado en fuentes públicas. Incluir un dominio, redirección o IP no implica titularidad maliciosa ni compromiso confirmado, ya que puede tratarse de infraestructura de terceros comprometida o de redirecciones puntuales observadas durante el análisis.

---

## Documento de Evidencia

* **Archivo:** [`Reporte_Analisis_Phishing_Bono_Mujer_2026.pdf`](./Reporte_Analisis_Phishing_Bono_Mujer_2026.pdf)
* **Alcance del análisis:**
  * Investigación OSINT y de infraestructura centrada en el dominio inicial `rdbonomujer2026[.]org` y cadenas de redirección asociadas (`teatrosluchana[.]es`, `luchanakids[.]es`).
  * Revisión de registros WHOIS, *nameservers* compartidos (`airi[.]azk1[.]net`, `marina[.]azk1[.]net`) y posibles técnicas de evasión mediante redirecciones encadenadas (*Redirect Chain Obfuscation*).
  * Observación de elementos de ingeniería social (comentarios automatizados con marcas de tiempo recientes, testimonios simulados y suplantación de portales institucionales) y anomalías en certificados TLS.
  * Consulta de reputación y detecciones de *phishing* en motores de seguridad (incluyendo resultados reportados en VirusTotal para `luchanakids[.]es` y `chileatiende[.]org`), junto con IoC defangueados, evaluación de riesgo y recomendaciones defensivas.

---

## Herramientas y Metodología
* **Reputación y escaneo:** VirusTotal, `urlscan.io`, AbuseIPDB, Shodan.
* **Infraestructura y red:** Consultas WHOIS, enumeración de registros DNS, validación de certificados TLS y análisis observacional del comportamiento web y redirecciones.

---

**Autor:** Angel Maldonado — *Analista de Ciberseguridad (Blue Team / Threat Intelligence)*
