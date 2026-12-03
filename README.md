# ⚓ Optimizador Cuántico de Asignación de Muelles y Carga (Port de Tarragona)

Prototipo operativo híbrido cuántico-clásico desarrollado en **Python, IBM Qiskit (QAOA / QUBO) y Streamlit** para resolver la asignación óptima de atraques, control de calado por marea y reducción de costes por demora (*demurrage*) en el **Port de Tarragona**.

🔗 **Prueba la aplicación en vivo aquí:** https://proyecto8-muelles-port-tarragona.streamlit.app/

<img width="1918" height="877" alt="Captura de pantalla 2026-12-03 201851" src="https://github.com/user-attachments/assets/452cc1d4-32f5-4a49-af87-b490839cef2e" />
<img width="1899" height="925" alt="Captura de pantalla 2026-12-03 202003" src="https://github.com/user-attachments/assets/0e98e6bc-32fe-490d-845a-69bb9f79fe8f" />


## 🚀 Capacidades Técnicas e Industriales
* **Gestión Dinámica de Calado y Mareas:** Ajusta en tiempo real la profundidad útil de cada muelle del Port de Tarragona según la variación de marea y el resguardo bajo quilla, evitando bloqueos y riesgos operativos.
* **Comparativa Ejecutiva Antes vs. Ahora:** Contrasta la asignación tradicional por orden de llegada frente a la optimización combinatoria **QAOA (8 cúbits)**, midiendo el ahorro económico por ventana portuaria y el impacto anual estimado.
* **Manifiestos Personalizables:** Permite cargar tablas propias de buques en **CSV o Excel** con calados, tiempos de descarga y penalizaciones por hora de espera.

## 🔬 Transparencia y Adaptabilidad
Motor ejecutado sobre simulador cuántico **IBM Qiskit (`StatevectorSampler` + `QAOA`)** con formulación **QUBO**. Tanto las batimetrías de los muelles como los horarios de marea y tarifas son 100 % adaptables a medida a los sistemas de gestión de tráfico marítimo (PCS) de cualquier autoridad portuaria.

## 📩 Contacto y Colaboración Técnica
* **Autora:** Cindy De Mota (`nhemesysgonzalez@gmail.com`)
* **Sugerencias y Personalización:** [Abrir consulta en Issues](../../issues)
