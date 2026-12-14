<div align="center">
  <img src="./assets/banner.svg" alt="Javier Martínez López — Robotics, Computer Vision &amp; Industrial Computing" width="100%" />

  <br /><br />

  <p>
    <a href="https://www.linkedin.com/in/javier-martinez-lopez-cc">
      <img src="https://img.shields.io/badge/LinkedIn-Javier_Mart%C3%ADnez_L%C3%B3pez-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    &nbsp;
    <a href="mailto:byjavier349@icloud.com">
      <img src="https://img.shields.io/badge/Email-byjavier349%40icloud.com-EA4335?style=for-the-badge&logo=apple&logoColor=white" alt="Email" />
    </a>
    &nbsp;
    <img src="https://img.shields.io/badge/Ubicaci%C3%B3n-Valencia%2C_Espa%C3%B1a-1e293b?style=for-the-badge&logo=googlemaps&logoColor=38bdf8" alt="Valencia, España" />
  </p>
</div>

---

### 👨‍💻 Sobre mí

Ingeniero en formación de último curso del **Grado en Ingeniería Robótica e Informática Industrial (GIIROB)** en la **Universitat Politècnica de València (ETSINF – UPV)**. Me especializo en la intersección entre **robótica autónoma, percepción 3D, software de tiempo real y comunicaciones industriales seguras**.

- 🔬 **Trabajo Fin de Grado actual:** Evaluación y benchmarking cuantitativo de arquitecturas de **SLAM Visual 3D** (*ORB-SLAM3* clásico frente a *NVIDIA Isaac cuVSLAM* acelerado con *TensorRT*) y navegación autónoma (*Nav2*) sobre un gemelo digital fotorrealista en **NVIDIA Isaac Sim 6.2** y **ROS 2**.
- ⚙️ **Cómo construyo software:** Arquitecturas desacopladas en contenedores **Docker**, prototipado científico y herramientas en **Python**, implementación eficiente en **C / C++ (Qt)** e integración con buses industriales (**DDS/RTPS, OPC UA, Modbus TCP**) bajo criterios de ciberseguridad **IEC 62443**.
- 🐧 **Entorno diario:** Arch Linux (Hyprland), Docker Compose, aceleración GPU NVIDIA (CUDA / TensorRT), Git y diagnóstico de red a nivel de paquete con Wireshark / `tshark`.

---

### 🚀 Proyectos Destacados

<table>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">🤖 Gemelo Digital, SLAM Visual 3D &amp; Nav2</h4>
      <p align="center">
        <a href="https://github.com/jmlGustave/V3D/tree/main/TFG">
          <img src="./assets/card-tfg-isaac.svg" width="100%" alt="Arquitectura TFG NVIDIA Isaac Sim y ROS 2" />
        </a>
      </p>
      <p>
        Arquitectura modular contenerizada de baja latencia sobre DDS que acopla simulación fotorrealista con Ray Tracing RTX en <strong>NVIDIA Isaac Sim 6.2</strong> con percepción 3D (<code>PCL VoxelGrid</code>, <code>OctoMap</code>), navegación autónoma (<strong>Nav2</strong>) y evaluación matemática (<code>evo</code> APE/RPE) comparando <strong>ORB-SLAM3</strong> e <strong>Isaac cuVSLAM</strong> (&gt;65 FPS estéreo HD en tiempo real).
      </p>
      <p align="center">
        <code>Isaac Sim 6.2</code> · <code>ROS 2</code> · <code>TensorRT</code> · <code>PCL</code> · <code>Nav2</code> · <code>Docker</code>
      </p>
      <p align="center">
        <a href="https://github.com/jmlGustave/V3D/tree/main/TFG"><strong>Ver proyecto →</strong></a>
        &nbsp;·&nbsp;
        <a href="https://github.com/jmlGustave/V3D/blob/main/TFG/Arquitectura.md"><strong>Diagrama UML →</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">🛡️ Ciberseguridad OT en Celda Robotizada (DDS / OPC UA)</h4>
      <p align="center">
        <a href="https://github.com/jmlGustave/industrial-networks-ot-security">
          <img src="./assets/card-ot-security.svg" width="100%" alt="Arquitectura Ciberseguridad Industrial DDS y OPC UA" />
        </a>
      </p>
      <p>
        Virtualización de una subred industrial OT (Nivel 1/2 Purdue) con cámara de inspección por visión y controlador de brazo clasificador sobre <strong>eProsima Fast-DDS (RTPS/UDPv4)</strong> y <strong>OPC UA</strong>. Incluye auditoría de paquetes, vectores mapeados a <strong>MITRE ATT&amp;CK for ICS</strong> y securización criptográfica nodo a nodo (PKI X.509 / IEC 62443).
      </p>
      <p align="center">
        <code>Fast-DDS / RTPS</code> · <code>OPC UA</code> · <code>Docker</code> · <code>IEC 62443</code> · <code>Wireshark</code>
      </p>
      <p align="center">
        <a href="https://github.com/jmlGustave/industrial-networks-ot-security"><strong>Ver repositorio →</strong></a>
        &nbsp;·&nbsp;
        <a href="https://github.com/jmlGustave/industrial-networks-ot-security/tree/main/DDS"><strong>Laboratorio DDS →</strong></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4 align="center">🧭 Navegación Autónoma &amp; Control en ROS 2</h4>
      <p align="center">
        <a href="https://github.com/jmlGustave/ROS2">
          <img src="./assets/card-ros2-mobile.svg" width="100%" alt="Pipeline de Navegación de Robots Móviles en ROS 2" />
        </a>
      </p>
      <p>
        Colección de paquetes modulares en <strong>ROS 2</strong> para robótica móvil sobre <em>TurtleBot3</em> en <strong>Gazebo</strong> y <strong>CoppeliaSim</strong>: controladores cinemáticos en lazo cerrado, seguimiento geométrico de rutas (<em>Pure Pursuit</em>), evasión reactiva mediante histogramas polares (<em>VFH</em>) y construcción de mapas con SLAM 2D.
      </p>
      <p align="center">
        <code>ROS 2</code> · <code>Python</code> · <code>C++</code> · <code>Gazebo</code> · <code>CoppeliaSim</code> · <code>SLAM</code>
      </p>
      <p align="center">
        <a href="https://github.com/jmlGustave/ROS2"><strong>Ver repositorio →</strong></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4 align="center">⚓ Carta Náutica Interactiva en C++ / Qt &amp; SQLite</h4>
      <p align="center">
        <a href="https://github.com/jmlGustave/QT">
          <img src="./assets/card-cpp-qt.svg" width="100%" alt="Aplicación C++ Qt de Navegación sobre Carta Náutica" />
        </a>
      </p>
      <p>
        Aplicación nativa de escritorio desarrollada en <strong>C++ y Qt Widgets</strong> para resolución interactiva de problemas de navegación marítima sobre carta náutica: herramientas vectoriales SVG a medida (transportador, regla, compás), zoom/pan fluido, gestión de perfiles de usuario e historial persistente en <strong>SQLite</strong>.
      </p>
      <p align="center">
        <code>C++</code> · <code>Qt</code> · <code>QGraphicsView</code> · <code>SQLite</code> · <code>SVG</code>
      </p>
      <p align="center">
        <a href="https://github.com/jmlGustave/QT"><strong>Ver repositorio →</strong></a>
      </p>
    </td>
  </tr>
</table>

---

### 📂 Otros Repositorios y Laboratorios de Ingeniería

| Proyecto / Laboratorio | Tecnologías Clave | Descripción Técnica |
| :--- | :--- | :--- |
| **[Visión por Computador & Clasificación (`V3D/Cards`)](https://github.com/jmlGustave/V3D/tree/main/Cards)** | `Python` · `OpenCV` · `scikit-learn` · `NumPy` | Pipeline completo de preprocesamiento, segmentación morfológica, etiquetado automático de motivos y clasificación supervisada mediante *k-NN*. |
| **[Control Discreto & Filtrado Digital](https://github.com/jmlGustave/discrete-control-embedded-systems)** | `MATLAB` · `PID Discreto` · `DSP` | Identificación experimental de sistemas dinámicos, diseño de filtros digitales (Butterworth y elípticos) y sintonización/validación en frecuencia y tiempo de controladores PID. |
| **[Arquitecturas de Red Industrial (`PKT` & `OPC-UA`)](https://github.com/jmlGustave/industrial-networks-ot-security)** | `TCP/IP` · `VLANs` · `OPC UA` · `DNS/DHCP` | Diseño de topologías segmentadas IT/OT, direccionamiento, enrutamiento y comunicación industrial segura cliente-servidor. |

---

### 🛠️ Stack Tecnológico

**Lenguajes, Desarrollo & Escritorio**  
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat-square&logo=mathworks&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

**Robótica, Simulación Física & Percepción 3D**  
![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![NVIDIA Isaac Sim](https://img.shields.io/badge/NVIDIA_Isaac_Sim_6.2-76B900?style=flat-square&logo=nvidia&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT_%2F_cuVSLAM-76B900?style=flat-square&logo=nvidia&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PCL](https://img.shields.io/badge/Point_Cloud_Library_(PCL)-0f172a?style=flat-square&logo=buffer&logoColor=38bdf8)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo_%2F_CoppeliaSim-FF6600?style=flat-square&logo=gazebo&logoColor=white)
![ABB Robotics](https://img.shields.io/badge/ABB_RobotStudio_(RAPID)-FF0009?style=flat-square&logo=abb&logoColor=white)

**Sistemas, Automatización Industrial & Ciberseguridad OT**  
![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=flat-square&logo=archlinux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Fast-DDS](https://img.shields.io/badge/Fast--DDS_%2F_RTPS-1e3a5f?style=flat-square)
![OPC UA](https://img.shields.io/badge/OPC_UA_%2F_Modbus_TCP-0ea5e9?style=flat-square)
![PLC / SCADA](https://img.shields.io/badge/PLCs_%2F_SCADA_%2F_HMI-334155?style=flat-square)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![IEC 62443](https://img.shields.io/badge/OT_Security_(IEC_62443_%2F_MITRE_ICS)-4f46e5?style=flat-square)
