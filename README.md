# 🧩 **ros_commons**

Pacote criado durante a disciplina de **Robótica**, com o objetivo de centralizar **recursos e macros compartilhadas** entre diferentes simulações do projeto **ROSbot 3**.  
Ele reúne utilitários de configuração, arquivos URDF reutilizáveis e *launchers* prontos para acelerar o desenvolvimento e a validação de novos comportamentos do robô.

---

## 📦 **Conteúdo**

📁 **config/**  
- `steering.rqt` → layout salvo do painel **RQT** para teleoperação diferencial.

🚀 **launch/**  
- `rqt.launch` e `rqt_steering.launch` → lançadores prontos para abrir o **RQT** com plugins de monitoramento de tópicos e publicação de comandos de velocidade.

🧱 **urdf/**  
- `domain.xacro` → macros genéricas reutilizáveis em múltiplas descrições do robô.  
- `gazebo.xacro` → extensões específicas para simulação no **Gazebo**, incluindo sensores e controladores.

---

## ⚙️ **Principais Recursos**

- 🛞 **Macro `skid_steer_controller`**  
  Permite configurar rapidamente um controlador diferencial com **dois pares de rodas**, incluindo publicação opcional de **odometria** e **TFs**, diretamente no `gazebo.xacro`.

- 📡 **Macros de sensores aprimoradas**  
  `depth_camera` e `lidar_2d` já configuradas com **remapeamentos padrão de tópicos** e parâmetros de atualização ajustados para uso em simulações de aula.

---