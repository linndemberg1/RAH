# 🦎 Sistema de Busca e Resgate de Animais Silvestres com o Robô Ambiental Híbrido (RAH) Chico Mendes

## 📖 Sobre o projeto

Este repositório reúne os códigos, experimentos, modelos e documentos desenvolvidos durante a pesquisa de doutorado do Programa de Pós-Graduação em Informática (PPGI) da Universidade Federal da Paraíba (UFPB).

O objetivo da pesquisa é desenvolver um sistema inteligente para **busca, localização, identificação e resgate de animais silvestres** utilizando o **Robô Ambiental Híbrido (RAH) Chico Mendes**, combinando técnicas de Visão Computacional, Inteligência Artificial, Planejamento de Rotas e Robótica Móvel.

O projeto busca reduzir o tempo necessário para localizar animais em situações de risco, apoiar equipes de resgate e diminuir o impacto humano em ambientes naturais.

---

# 🎯 Objetivos

* Desenvolver um sistema de detecção automática de animais utilizando YOLOv8;
* Integrar sensores embarcados ao robô RAH;
* Planejar rotas inteligentes para inspeção ambiental;
* Priorizar animais de acordo com o grau de urgência do resgate;
* Auxiliar médicos veterinários e equipes ambientais durante operações em campo.

---

# 🔬 Tecnologias utilizadas

* Python
* YOLOv8
* OpenCV
* ROS2
* Gazebo
* MATLAB / Simulink
* C++
* Google Colab
* Git
* GitHub
* LaTeX

---

# 🤖 Robô utilizado

**Robô Ambiental Híbrido (RAH) Chico Mendes**

O RAH é uma plataforma robótica terrestre desenvolvida para aplicações ambientais, capaz de operar em terrenos irregulares e auxiliar em missões de monitoramento e resgate.

As principais funcionalidades investigadas nesta pesquisa incluem:

* navegação autônoma;
* visão computacional;
* planejamento de trajetórias;
* identificação de animais;
* apoio ao resgate da fauna.

---

# 🧠 Inteligência Artificial

O sistema utiliza modelos da família **YOLO (You Only Look Once)** para realizar a detecção em tempo real de diferentes espécies de animais.

Fluxo do processamento:

Imagem → YOLOv8 → Detecção → Classificação → Localização → Planejamento da rota → Resgate

---

# 📂 Estrutura do repositório

```text
RAH/
│
├── datasets/
│   ├── imagens
│   ├── labels
│
├── modelos/
│   ├── YOLOv8
│
├── simulacao/
│   ├── ROS2
│   ├── Gazebo
│
├── matlab/
│   ├── Controladores
│
├── notebooks/
│   ├── Google Colab
│
├── documentos/
│   ├── Artigos
│   ├── Dissertação
│
├── resultados/
│
└── README.md
```

---

# 📸 Etapas do sistema

1. Captura de imagens pelo robô;
2. Processamento das imagens;
3. Detecção dos animais utilizando YOLOv8;
4. Classificação da espécie;
5. Estimativa da posição do animal;
6. Definição da prioridade de atendimento;
7. Planejamento da rota do robô;
8. Apoio ao resgate.

---

# 📈 Linhas de pesquisa

* Robótica Móvel
* Inteligência Artificial
* Visão Computacional
* Aprendizado Profundo
* Planejamento de Rotas
* Busca e Resgate
* Conservação da Biodiversidade
* Robótica Ambiental

---

# 📚 Publicações relacionadas

Este repositório também contém materiais relacionados à pesquisa, incluindo:

* artigos científicos;
* revisões da literatura;
* algoritmos desenvolvidos;
* experimentos computacionais;
* simulações;
* resultados preliminares.

---

# 🚀 Trabalhos futuros

* Navegação totalmente autônoma;
* Fusão de sensores (RGB, térmica e LiDAR);
* Identificação individual de animais;
* Estimativa de distância dos animais;
* Mapeamento ambiental em tempo real;
* Integração com drones para missões cooperativas;
* Garras robóticas bioinspiradas para apoio ao resgate.

---

# 👨‍💻 Autor

**José Linndemberg Andrade**

Programa de Pós-Graduação em Informática (PPGI)

Centro de Informática

Universidade Federal da Paraíba (UFPB)

---

# 👨‍🏫 Orientação

Professor Dr. Tiago Nascimento

Professor Dr. Davi Santos

Programa de Pós-Graduação em Informática

Universidade Federal da Paraíba (UFPB)

---

# 📄 Licença

Este projeto é destinado a fins acadêmicos e científicos.

Sinta-se à vontade para utilizar os códigos, desde que a fonte seja devidamente citada.

---

## ⭐ Se este projeto foi útil

Considere deixar uma ⭐ no repositório para apoiar o desenvolvimento da pesquisa.
