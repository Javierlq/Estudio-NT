# Resumen de Conceptos — Tecnologías Emergentes

Guía de estudio que integra los conceptos clave de las 11 tecnologías analizadas en los informes del curso *Nuevas Tecnologías en la Organización*.

## Índice

1. [Inteligencia Artificial (IA) Generativa y Predictiva](#t1-inteligencia-artificial-ia-generativa-y-predictiva)
2. [Big Data, Análisis de Datos e Inteligencia de Decisión](#t2-big-data-análisis-de-datos-e-inteligencia-de-decisión)
3. [5G, 6G y Conectividad Avanzada](#t4-5g-6g-y-conectividad-avanzada)
4. [Blockchain y Criptomonedas](#t5-blockchain-y-criptomonedas)
5. [Ciberseguridad basada en IA y Zero Trust](#t6-ciberseguridad-basada-en-ia-y-zero-trust)
6. [Computación en la Nube, Multicloud, DaaS y Data Fabric](#t7-computación-en-la-nube-multicloud-daas-y-data-fabric)
7. [Low-Code / No-Code](#t8-low-code--no-code)
8. [Realidad Aumentada, Virtual, Metaverso Empresarial y Gemelos Digitales](#t9-realidad-aumentada-virtual-metaverso-empresarial-y-gemelos-digitales)
9. [Robótica, Automatización (RPA 2.0) e Impresión 3D](#t10-robótica-automatización-rpa-20-e-impresión-3d)
10. [Electromovilidad y Baterías](#t11-electromovilidad-y-baterías)
11. [Hidrógeno Verde, Energía Renovable y Green IT](#t12-hidrógeno-verde-energía-renovable-y-green-it)

---

## T1: Inteligencia Artificial (IA) Generativa y Predictiva

**Definición:** La IA es un sistema basado en máquinas que, a partir de entradas y objetivos definidos por personas, genera predicciones, recomendaciones, contenido o decisiones. La **IA predictiva** anticipa resultados probables analizando datos históricos (reduce incertidumbre). La **IA generativa** produce contenido nuevo (texto, imágenes, audio, video, código) a partir de patrones aprendidos.

**Conceptos clave:**
- Jerarquía: IA → Machine Learning → Deep Learning → modelos fundacionales generativos.
- Evolución en 4 etapas: fundacional, simbólica, estadística, generativa.
- Hito técnico: el *transformer* (2017, "Attention Is All You Need") eliminó recurrencia/convoluciones; GPT-3 demostró que escalar modelos mejora el desempeño (few-shot learning); los modelos de difusión (DDPM) habilitaron la síntesis de imágenes.

**Componentes/arquitectura:**
- Capa de datos (recolección, calidad, trazabilidad) — ISO/IEC 23053, familia ISO 5259.
- Modelo de aprendizaje (regresión, árboles, redes neuronales / transformers, difusión).
- Infraestructura de entrenamiento e inferencia (nube, GPU).
- Interfaz humano-IA (dashboards/APIs en predictiva; conversacional/multimodal en generativa).
- Monitoreo, evaluación y gobernanza continua (AI RMF de NIST: *govern, map, measure, manage*).

**Estándares:** ISO/IEC 22989 (terminología), ISO/IEC 23053 (marco ML), ISO/IEC 42001 (gestión de IA), ISO/IEC 23894 (gestión de riesgo IA), NIST AI RMF + perfil generativo (gobernanza, procedencia, pruebas TEVV, divulgación de incidentes), C2PA (procedencia de contenido).

**Aplicaciones:** detección de fraude, mantenimiento predictivo, demanda (predictiva); asistencia conversacional, redacción, programación, diseño (generativa). Casos: Runway (video generativo, cofundado por chilenos), GitHub Copilot/Claude Code/Codex (agentes de programación).

**Ventajas:** mejora productividad y reduce tiempos de creación de contenido/código; predictiva reduce incertidumbre operativa.

**Desafíos:** alucinaciones/confabulación, sesgos, opacidad, alto costo computacional, regulación incipiente (AI Act europeo), desplazamiento/transformación de roles, sostenibilidad energética.

**Términos importantes:** *few-shot learning*, *fine-tuning*, *confabulación*, *TEVV*, *Content Credentials*, *AI Act*.

---

## T2: Big Data, Análisis de Datos e Inteligencia de Decisión

**Definición:** El **Big Data** es la infraestructura para manejar volúmenes masivos de datos (las "5 V": Volumen, Velocidad, Variedad, Veracidad, Valor). El **Análisis de Datos** extrae patrones (descriptivo, diagnóstico, predictivo, prescriptivo). La **Inteligencia de Decisión (DI)** es la disciplina que diseña, modela y ejecuta decisiones, integrando esas predicciones con reglas de negocio y restricciones.

**Conceptos clave:**
- Evolución: BI tradicional (1970-1990, SQL/RDBMS) → infraestructura distribuida (Hadoop, 2006) → tiempo real/cloud (Spark) → sistematización de la decisión (DI, 2020+).
- Arquitectura **Data Lakehouse** (combina Data Lake + Data Warehouse) con flujo de datos en capas: bronce (crudo) → plata (limpio) → oro (listo para análisis).
- Arquitectura **Lambda/Kappa**: capa batch (histórico) + capa streaming (tiempo real).

**Componentes/arquitectura:**
- **Big Data Core:** HDFS/S3/Blob Storage, Spark (in-memory), Flink (streaming), NoSQL (MongoDB, Cassandra, Neo4j).
- **Analytics Core:** Scikit-learn, TensorFlow/PyTorch, Airflow/dbt (ETL/ELT).
- **DI Core:** DMN (modelado de reglas), motores de reglas de negocio (Drools), simulación (Monte Carlo, gemelos digitales).
- Plano de Control (Motor de Políticas + Administrador de Políticas) vs. Plano de Datos.

**Estándares:** Parquet/Avro (formatos columnares), DMN, REST/gRPC/MQTT, ISO/IEC 27001, TLS 1.3.

**Aplicaciones:** detección de fraude bancario en tiempo real, optimización de inventario (retail), smart grids, mantenimiento prescriptivo industrial, logística (UPS ORION), minería (Codelco CIO).

**Ventajas:** decisiones automatizadas/asistidas, reducción de errores humanos, agilidad ante volatilidad de mercado.

**Desafíos:** silos de datos, "caja negra" (explicabilidad), sesgos algorítmicos, déficit de talento híbrido (ciencia de datos + teoría de decisiones), deuda técnica en infraestructura legada.

**Términos importantes:** *Data Lakehouse*, *DMN*, *Data Mesh/Fabric*, *Edge Intelligence*, *Agentic AI*, *human-in-the-loop*.

---

## T4: 5G, 6G y Conectividad Avanzada

**Definición:** El **5G** es la quinta generación de redes móviles (3GPP Release 15+), con arquitectura *cloud-native* basada en servicios (5GC). El **6G** (post-2030) operará en bandas de terahercios con IA nativa en la red. La **conectividad avanzada** integra fibra, Wi-Fi 6/7, satélites LEO y FWA además de 5G/6G.

**Conceptos clave:**
- Evolución 1G (analógica, voz) → 2G (digital, SMS) → 3G (datos móviles) → 4G/LTE (all-IP, "economía de apps") → 5G (ecosistema) → 6G (inteligencia ubicua).
- Tres pilares del 5G: **eMBB** (banda ancha mejorada), **uRLLC** (baja latencia ultraconfiable), **mMTC** (IoT masivo).
- 6G introduce **JCAS** (la red actúa como radar), **AI-Native**, convergencia físico-digital (gemelos digitales de la red).

**Componentes/arquitectura:**
- RAN desagregada: CU (Central Unit) + DU (Distributed Unit) + RRU; Massive MIMO/beamforming.
- Núcleo 5GC: arquitectura de microservicios (AMF, SMF, UPF, NEF).
- **Network Slicing** (redes lógicas dedicadas por caso de uso) y **Edge Computing/MEC** (procesamiento cercano al usuario).
- Releases 3GPP: 15 (5G NSA), 16 (5G SA, uRLLC), 17 (RedCap, NTN), 18-20 (5G-Advanced).

**Estándares/comparativa:** 5G SA vs NSA; 6G usará THz (100GHz-10THz), RIS (superficies inteligentes reconfigurables), redes no terrestres (NTN: LEO/MEO/GEO).

**Aplicaciones:** manufactura (redes privadas, ej. Bosch), telemedicina (Puerto Montt, Chile), FWA residencial, V2X automotriz, mantenimiento remoto con AR (Lufthansa Technik).

**Ventajas:** baja latencia, alta densidad de conexión, habilita Industria 4.0/5.0, nuevos modelos (NaaS, MaaS, DaaS).

**Desafíos:** cobertura mmWave/THz limitada (atenuación, obstáculos), alto consumo energético, brecha digital rural/urbana, neutralidad de red vs. slicing, responsabilidad legal en sistemas autónomos.

**Términos importantes:** *Network Slicing*, *MEC*, *RIS*, *JCAS*, *NTN*, *RedCap*, *5G SA/NSA*.

---

## T5: Blockchain y Criptomonedas

**Definición:** **Blockchain** es un libro contable distribuido, inmutable y descentralizado que registra transacciones en bloques enlazados criptográficamente. Las **criptomonedas** son activos digitales que usan criptografía para asegurar transacciones sin autoridad central.

**Conceptos clave:**
- Evolución: bases criptográficas (1970-90, funciones hash) → Bitcoin (2008-09, Nakamoto) → Ethereum y *smart contracts* (2015, Blockchain 2.0) → Web3/DeFi/NFTs (2020+).
- **Web3:** evolución de internet hacia descentralización y propiedad digital de datos, en contraste con Web2 centralizada.
- Jerarquía Blockchain 1.0 (criptomonedas) → 2.0 (dApps con smart contracts).

**Componentes/arquitectura:**
- Nodos (validan y replican el libro contable), red P2P, bloques con hash encadenado, algoritmos de consenso, wallets (claves pública/privada).
- **Smart contracts** ejecutados en máquinas virtuales (ej. Ethereum Virtual Machine).
- Consenso: **Proof of Work** (alto consumo energético) vs. **Proof of Stake** (más eficiente).
- Escalabilidad: soluciones **Layer 2** (Optimistic Rollups, zk-Rollups).

**Estándares:** ERC-20 (tokens fungibles), ERC-721 (NFTs/no fungibles).

**Aplicaciones:** DeFi (préstamos/intercambios sin bancos), NFTs (arte, gaming), pagos internacionales (Ripple), supply chain (trazabilidad), identidad digital soberana, DAOs. Casos Chile: CNE (trazabilidad eléctrica), Enel (certificación energía renovable).

**Ventajas:** elimina intermediarios, transparencia auditable, reduce costos/tiempos en transferencias, inclusión financiera.

**Desafíos:** escalabilidad limitada (TPS bajo vs. sistemas centralizados), alto consumo energético (PoW), uso en actividades ilícitas, volatilidad/especulación, regulación incierta, complejidad técnica (UX deficiente).

**Términos importantes:** *Smart contract*, *PoW/PoS*, *Layer 2*, *DAO*, *DeFi*, *Web3*, *CBDC*.

---

## T6: Ciberseguridad basada en IA y Zero Trust

**Definición:** **Zero Trust** es una filosofía de arquitectura de seguridad ("nunca confiar, siempre verificar") que elimina la confianza implícita del modelo perimetral tradicional ("castillo y foso"). La **IA** es el motor que escala esta verificación mediante análisis de comportamiento en tiempo real.

**Conceptos clave:**
- Origen: John Kindervag/Forrester acuña "Zero Trust" (2010); Google implementa BeyondCorp tras la Operación Aurora (2014); la pandemia y el trabajo remoto (2020+) impulsan su masificación con IA/ML.
- Tres principios NIST: verificación explícita y continua, privilegio mínimo (POLP, *Just-In-Time access*), asumir la brecha (*Assume Breach*).
- **UEBA** (User and Entity Behavior Analytics): detecta anomalías de comportamiento para bloquear accesos sospechosos.

**Componentes/arquitectura:**
- IAM (autenticación adaptativa), EDR/XDR (salud del dispositivo), Microsegmentación (evita movimiento lateral), SIEM/SOAR (analítica y respuesta automatizada).
- Separación NIST: Plano de Control (Motor de Políticas + Administrador de Políticas) y Plano de Datos (Punto de Aplicación de Políticas/PEP).
- Flujo: usuario solicita acceso → PEP intercepta → PDP evalúa riesgo con IA → PEP ejecuta conexión cifrada.

**Estándares/marco legal:** NIST SP 800-207, ISO/IEC 27001, Ley N°21.663 (Ley Marco de Ciberseguridad, Chile — crea ANCI y CSIRT), Ley N°21.719 (protección de datos), Ley de IA (Boletín 16821-19).

**Aplicaciones:** acceso remoto sin VPN, protección multicloud, sector financiero (anti-ransomware) y salud (IoT médico). Casos: Banco de Chile (post-fraude 2018, UEBA), Google BeyondCorp (Trust Score dinámico).

**Ventajas:** erradica movimiento lateral, reduce tiempo de triaje de horas a milisegundos, previene pérdidas por ransomware (mercado Zero Trust: USD 42.280M en 2025).

**Desafíos:** deuda técnica en sistemas SCADA/PLC legados (sin capacidad para MFA), "caja negra" en modelos ML, hipervigilancia/privacidad laboral, deepfakes que vulneran biometría, déficit de +28.000 especialistas en Chile.

**Términos importantes:** *UEBA*, *POLP*, *PEP/PDP*, *SASE*, *Trust Score*, *MFA*, *Assume Breach*.

---

## T7: Computación en la Nube, Multicloud, DaaS y Data Fabric

**Definición:** La **computación en la nube** (NIST) es el acceso bajo demanda a recursos informáticos compartidos. **DaaS** (Data as a Service) entrega datos gestionados como servicio vía la nube. **Data Fabric** es una arquitectura que integra datos heterogéneos (on-premise/multicloud) mediante metadatos activos e IA.

**Conceptos clave:**
- Evolución: *utility computing* (1961, McCarthy) → mainframes/cliente-servidor → AWS (2006, inicio de la era cloud) → nube híbrida/multicloud (2010-15) → DaaS y Data Fabric (Gartner, 2017+).
- Modelos de servicio: **IaaS**, **PaaS**, **SaaS**. Modelos de despliegue: pública, privada, híbrida, comunitaria.
- **Nube híbrida** (on-premise + pública) vs. **Multicloud** (2+ proveedores públicos, sin necesidad de on-premise). 89% de empresas usan multicloud (Flexera 2024).

**Componentes/arquitectura:**
- Infraestructura: virtualización (Docker/Kubernetes), SDN, almacenamiento distribuido (S3/Blob).
- Multicloud: Terraform/Pulumi (IaC), Service Mesh (Istio), API Gateway, identidad federada (OAuth2/OIDC).
- DaaS: data lake/warehouse, pipelines ETL/ELT, catálogo de datos, motor de consultas (Presto/BigQuery).
- Data Fabric en capas: fuentes → integración/virtualización → metadatos/conocimiento → servicios de datos → gobernanza.

**Estándares:** ISO/IEC 17788, ISO/IEC 27017, CSA STAR, GDPR/Ley 19.628, OData, FAIR Principles.

**Aplicaciones:** banca (Banco de Chile, cloud híbrida regulada), streaming/ML (Netflix, multicloud + catálogo Metacat), salud, gobierno, minería.

**Ventajas:** agilidad/elasticidad, alcance global, acceso a IA/computación cuántica como servicio, reducción de CAPEX a OPEX.

**Desafíos:** *vendor lock-in*, complejidad de gestión multicloud, latencia en aplicaciones críticas, soberanía digital (CLOUD Act vs. GDPR), integración con sistemas legados.

**Términos importantes:** *IaaS/PaaS/SaaS*, *Data Lakehouse*, *vendor lock-in*, *FinOps*, *Data Mesh*, *Cloud Soberana*.

---

## T8: Low-Code / No-Code

**Definición:** **Low-Code** reduce (no elimina) el código mediante interfaces visuales, dirigido a desarrolladores profesionales/semi-técnicos. **No-Code** elimina la necesidad de programar, dirigido a "ciudadanos desarrolladores" (*citizen developers*, término de Gartner) sin formación técnica.

**Conceptos clave:**
- Antecedentes: lenguajes 4GL (años 80), Access/FileMaker (90s) → Forrester acuña "Low-Code" (2014) → consolidación (Mendix, OutSystems, Bubble, Power Apps) → pandemia COVID-19 como catalizador (2020) → integración de IA generativa (2021+).
- Espectro continuo: No-Code puro (Glide) → No-Code avanzado (Airtable) → Low-Code (Bubble) → Low-Code enterprise (OutSystems/Mendix).

**Componentes/arquitectura:**
- UI Builder (drag-and-drop), motor de datos visual, motor de workflows/automatización, motor de lógica de negocio, gestor de integraciones/APIs, sistema de roles, analítica integrada.
- Dos modelos de generación: **interpretación en tiempo real** (dependencia total de la plataforma) vs. **generación de código real** (exportable, reduce *lock-in*; ej. OutSystems→C#, Mendix→Java).
- Arquitectura típica de 3 capas: Frontend (PWA/móvil) → Lógica de negocio (microservicios/serverless) → Datos (APIs/conectores).

**Estándares:** BPMN 2.0, OpenAPI/Swagger, OAuth2/OIDC, OData.

**Aplicaciones:** automatización de procesos (Power Automate, Zapier), apps internas (Retool, Glide), e-commerce (Webflow, Shopify), IA sin código (Voiceflow, n8n). Casos: ENTEL Chile (Power Platform + Center of Excellence), NASA (Airtable para gestión de proyectos).

**Ventajas:** time-to-market de meses a días/horas, costo 10-20x menor, descongestiona TI, ROI promedio 509% en 3 años (OutSystems).

**Desafíos:** escalabilidad limitada, performance subóptima, deuda técnica oculta, *shadow IT* sin gobernanza, brechas de seguridad por falta de formación de ciudadanos desarrolladores.

**Términos importantes:** *citizen developer*, *Center of Excellence (CoE)*, *shadow IT*, *vendor lock-in*, *Composable Business*.

---

## T9: Realidad Aumentada, Virtual, Metaverso Empresarial y Gemelos Digitales

**Definición:** La **RA** superpone información digital sobre el mundo físico real. La **RV** sustituye totalmente la percepción física por un entorno sintético inmersivo (HMD). Un **Gemelo Digital** es una réplica virtual dinámica y sincronizada bidireccionalmente con un sistema físico. El **Metaverso Empresarial** es un entorno virtual persistente y compartido orientado a productividad corporativa (vs. metaverso de consumo).

**Conceptos clave:**
- Evolución: "Espada de Damocles" de Sutherland (1968) → término "Realidad Virtual" (Lanier, 1987) → RA en Boeing (1990) → smartphones/Layar (2009) → Oculus Rift/HoloLens/ARKit/ARCore (2012-2018) → metaverso (Meta, 2021) y Gemelos Digitales industriales (Omniverse, Azure Digital Twins).
- Niveles de madurez de un Gemelo Digital: descriptivo → diagnóstico → predictivo → prescriptivo.
- RA usa SLAM (mapeo sin marcadores) y geolocalización; RV requiere ≥90Hz de refresco para evitar cinetosis.

**Componentes/arquitectura:**
- Hardware: HMD (Quest, Varjo), gafas RA (HoloLens, Magic Leap), eye-tracking, hápticos, GPUs (NVIDIA RTX).
- Software: Unity/Unreal, plataformas de gemelos digitales (Omniverse, ThingWorx), metaverso empresarial (Microsoft Mesh).
- Arquitectura del metaverso: infraestructura → identidad → activos digitales → colaboración → integración (APIs con ERP/PLM/CRM).

**Estándares:** OpenXR, glTF, USD (Universal Scene Description), ISO/IEC 27001, IEEE P2048.

**Aplicaciones:** ensamblaje guiado (Airbus, -40% tiempo), mantenimiento predictivo industrial, planificación quirúrgica, BIM en construcción, formación corporativa en RV.

**Ventajas:** reduce hasta 80% de prototipos físicos, acelera I+D (gemelos digitales: -53% costo desarrollo), mejora seguridad y accesibilidad.

**Desafíos:** fragmentación de estándares (ecosistemas cerrados), "twin gap" (desajuste modelo-realidad), privacidad/vigilancia (eye-tracking), adicción/desconexión, alto costo computacional.

**Términos importantes:** *SLAM*, *HMD*, *Digital Twin*, *twin gap*, *USD/OpenXR*, *foveated rendering*.

---

## T10: Robótica, Automatización (RPA 2.0) e Impresión 3D

**Definición:** **RPA** (Robotic Process Automation) son robots de software que emulan acciones humanas en interfaces digitales. **RPA 2.0** integra IA/ML para procesar datos no estructurados y manejar excepciones. La **manufactura aditiva** (impresión 3D) construye objetos agregando material capa por capa a partir de un diseño CAD (opuesto a la sustractiva, que elimina material).

**Conceptos clave:**
- Evolución: Unimate (1961, primer robot industrial) → estereolitografía (Chuck Hull, 1984) → FDM (Scott Crump, 1989) → expansión RPA post-crisis 2008 → **hiperautomatización** y **cobots** (Industria 5.0, 2020+, impulsados por pandemia y LLMs).
- **Hiperautomatización:** automatizar el máximo de procesos combinando RPA + IA/ML + low-code + minería de procesos.

**Componentes/arquitectura:**
- Robótica: sensores, actuadores, controlador (ROS), efector final.
- RPA 2.0: Estudio de Diseño (low-code), Orquestador, Bots Ejecutores (atendidos/desatendidos), conectores cognitivos (OCR, NLP/LLM).
- Impresión 3D: **FDM** (extrusión de filamento, económico) y **SLA** (fotopolimerización láser, alta resolución). Pipeline: CAD → Slicer → G-code → impresora.

**Estándares:** ISO 10218 / ISO TS 15066 (seguridad cobots), ISO 27001/GDPR/HIPAA (RPA), STL/3MF (formatos 3D), ASTM F2792.

**Aplicaciones:** conciliación bancaria automatizada, guías quirúrgicas/alineadores dentales (SLA), ensamblaje electrónico con cobots, biopresión 3D (tejidos), robots autónomos en logística. Casos: Casa-Semilla (primera vivienda impresa en 3D de Latinoamérica, U. del Bío-Bío), BMW IDAM (manufactura aditiva en metal + RPA cognitivo).

**Ventajas:** RPA 2.0 reduce fallas de ejecución (vs. reglas estáticas de RPA 1.0) mediante visión computacional/LLMs; impresión 3D con 0% desperdicio teórico y geometrías imposibles en manufactura tradicional; cobots con implementación en días (vs. semanas).

**Desafíos:** velocidad de impresión 3D inferior a inyección de plástico, dependencia de calidad de datos en RPA, *trade-off* seguridad/capacidad de carga en cobots, desplazamiento laboral, fabricación ilícita de armas ("armas fantasma"), vacíos legales de responsabilidad.

**Términos importantes:** *RPA 2.0*, *Hiperautomatización*, *cobot*, *FDM/SLA*, *Digital Provenance*, *Agent Washing*, *Zero-Ops*.

---

## T11: Electromovilidad y Baterías

**Definición:** La **electromovilidad** es un ecosistema ciberfísico que integra vehículos eléctricos, baterías, infraestructura de recarga inteligente y conectividad IoT — no es solo "auto con motor eléctrico", sino un nodo interactivo en una red eléctrica inteligente.

**Conceptos clave:**
- Evolución: primeros VE (Robert Anderson, 1830s) → un tercio del parque automotor en EE.UU. (1900) → eclipse por motor de combustión (Ford + petróleo barato) → resurgimiento (GM EV1, 1990s) → revolución ion-litio.
- **Vehículo Definido por Software (SDV):** migración desde decenas de ECUs aisladas hacia cómputo centralizado con hipervisores, permitiendo actualizaciones OTA y ejecución de IA (ADAS).
- Motores eléctricos: >90% eficiencia vs. 30-40% de motores de combustión.

**Componentes/arquitectura:**
- **BMS** (Battery Management System): monitorea carga/salud, gestiona térmica.
- **MCU** (Motor Control Unit): convierte DC↔AC, controla torque/velocidad.
- **VCU** (Vehicle Control Unit): cerebro central, gestiona eficiencia y frenado regenerativo.
- Red interna: Automotive Ethernet (reemplaza CAN bus) para soportar sensores ADAS.

**Estándares:** ISO 15118 (Plug & Charge, V2G, PKI/TLS), OCPP 2.0.1 (cargador↔sistema central), Automotive Ethernet, ISO/SAE 21434 (ciberseguridad automotriz), UN R155.

**Aplicaciones:** transporte público (buses eléctricos), logística de última milla, minería (reemplazo de diésel), V2H/V2B (batería como respaldo energético), **Battery-as-a-Service (BaaS)** e intercambio rápido de baterías (*battery swapping*). Casos: Red Movilidad Santiago (55% flota eléctrica, líder fuera de China), Shenzhen Bus Group (16.300 buses eléctricos desde 2017).

**Ventajas:** TCO menor (costo/km hasta 8x menor que diésel), menos mantenimiento, reducción de ruido (>40%) y emisiones locales (NOx, PM2.5).

**Desafíos:** fragmentación de protocolos (OCPP 1.6 vs. 2.0.1 sin retrocompatibilidad), dendritas/seguridad de baterías de litio, dilema ético del litio/cobalto (Salar de Atacama, Congo), alto CAPEX inicial, infraestructura eléctrica insuficiente para carga masiva.

**Términos importantes:** *BMS/MCU/VCU*, *SDV*, *V2G/V2H/V2B*, *BaaS*, *battery swapping*, *baterías de estado sólido (SSB)*, *baterías de sodio (Na-ion)*.

---

## T12: Hidrógeno Verde, Energía Renovable y Green IT

**Definición:** El **Hidrógeno Verde (H2V)** es hidrógeno producido por electrólisis del agua usando 100% energía renovable (cero emisiones netas); es un *vector energético*, no una fuente primaria. **Green IT** es el diseño, uso y disposición de infraestructura tecnológica de forma eficiente y ecológicamente responsable, con dos dimensiones: "sostenibilidad de las TI" y "sostenibilidad por las TI".

**Conceptos clave:**
- Hidrógeno gris (reformado de gas, ~830 Mt CO2/año global) vs. verde (electrólisis renovable, <0,1% del hidrógeno consumido hoy).
- Green IT origen: programa Energy Star (EPA, 1992) → evolución hacia disciplina holística con cloud/virtualización.
- Ambos en "Abismo de Desilusión" (H2V) o "Meseta de Productividad" (prácticas maduras de Green IT como *Free Cooling*).

**Componentes/arquitectura:**
- Electrólisis: **AEL** (alcalina, barata, madura), **PEM** (compacta, responde rápido a renovables intermitentes), **SOEC** (alta temperatura, mayor eficiencia, usa calor residual).
- Green IT en 3 capas: Hardware físico (métrica **PUE**), Sistema Operativo (ACPI, gestión de energía), Aplicación/Software (complejidad algorítmica, *Green Software*).

**Estándares:** ISO 22734 (electrolizadores), ISO/TS 19870 (huella de carbono H2), IEEE 1680.1 (hardware sostenible/EPEAT/TCO Certified), **SCI** (Software Carbon Intensity, ISO/IEC 21031, Green Software Foundation).

**Aplicaciones:** respaldo de centros de datos con celdas PEMFC (Microsoft, 3MW), e-fuels para transporte marítimo (amoníaco/e-metanol), Reducción Directa del Hierro (siderurgia), **Demand Shaping** (Google CICS: mueve cargas de cómputo hacia donde hay energía limpia). Casos Chile: HIF Haru Oni (e-fuels, Patagonia), Hidrógeno Verde Bahía Quintero.

**Ventajas:** descentraliza la geopolítica energética, reduce contaminación local (NOx, PM2.5), genera "green jobs" (proyección OIT: 24M empleos), mercado H2V podría llegar a 20% de demanda energética mundial en 2050.

**Desafíos:** baja densidad volumétrica del H2 (requiere compresión a 300-700 bar o licuefacción a -253°C), LCOH 2-3x más caro que hidrógeno gris, **Paradoja de Jevons** (eficiencia incentiva mayor consumo, ej. IA generativa), "colonialismo energético" (estrés hídrico en Atacama, comunidades indígenas), e-waste y minería de conflicto.

**Términos importantes:** *AEL/PEM/SOEC*, *PUE*, *SCI*, *Demand Shaping*, *Paradoja de Jevons*, *Zonas de Sacrificio Verdes*, *Book and Claim*.
