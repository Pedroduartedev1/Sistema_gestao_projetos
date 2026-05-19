# 📊 Sistema de Gestão de Projetos e Equipes

## 📖 Sobre o Projeto
Este projeto foi construído para centralizar a operação de eventos, eliminando gargalos de comunicação e garantindo rastreabilidade.  

A arquitetura foi projetada para proteger dados sensíveis e forçar o cumprimento de regras de negócios essenciais para o sucesso da operação.

---

# ⚙️ Principais Funcionalidades

• Gestão de Acessos  
- Perfis blindados:
  - Administrador  
  - Gerente  
  - Colaborador  

• Cadastro Estratégico de Projetos  
- Inclusão de dados focados em marketing e organização:
  - Título Inteiro  
  - Título Abreviado  
  - Texto Tema  
  - Categoria Foco  
  - Categoria Adicional  
  - E-mail de Contato  

• Trava de Responsabilidade  
- Impossibilidade sistêmica de criar um projeto sem alocação de um Gestor Responsável.  
- Regra de negócio aplicada via construtor.  

• Alocação de Equipes  
- Distribuição organizada de colaboradores por projeto.  

---

# 💻 Tecnologias e Padrões Utilizados

• Linguagem  
- Java (JDK 17+)  

• Arquitetura  
- MVC (Model - View - Controller) + Repository  

• Paradigma  
- Programação Orientada a Objetos (POO)  
- Encapsulamento  
- Construtores  
- Instanciação  

• Versionamento  
- Git  
- GitHub  

---

# 📂 Estrutura do Projeto (Padrão MVC)

• `model/`  
- Classes de negócio (`Usuario.java`, `Projeto.java`) com encapsulamento de dados.  

• `repository/`  
- Conexão e simulação do banco de dados (`UsuarioRepository.java`, `ProjetoRepository.java`).  

• `view/`  
- Interfaces de interação com o usuário (`SistemaView.java`).  

• `controller/`  
- Lógica de conexão entre telas e dados (`GestaoController.java`).  

• `Main.java`  
- Ponto de entrada e execução do sistema.  

---

# 🚀 Como Executar o Projeto

• Faça o download do arquivo `.zip`
OU clone este repositório:

```bash
git clone https://github.com/Pedroduartedev1/Sistema_gestao_projetos.git
```

• Abra a pasta do projeto em sua IDE de preferência:
- Eclipse IDE  
- IntelliJ IDEA  
- VS Code  

• Localize o arquivo `Main.java`.  

• Execute o arquivo `Main.java` para visualizar a simulação do sistema no console.  

---

# 👨‍💻 Autor

• Projeto desenvolvido por Pedro Duarte.  

---

# 📄 Licença

• Projeto desenvolvido para fins acadêmicos e educacionais.
