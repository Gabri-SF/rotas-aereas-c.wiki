# ✈️ Sistema de Gestão de Rotas Aéreas 2024

Bem-vindo à documentação oficial do **Rotas Aéreas C**. Este projeto foi desenvolvido para oferecer uma solução robusta e eficiente na gestão de infraestruturas aeroportuárias e cálculo de itinerários de voo, unindo algoritmos de pesquisa a um rigoroso controlo de memória.

---

### 🎯 Objetivo do Projeto
O software processa bases de dados de aeroportos e rotas mundiais para calcular trajetórias otimizadas entre dois pontos. O diferencial deste sistema é o tratamento dinâmico de dados e a eficiência na pesquisa de ligações com múltiplas escalas, garantindo a integridade da informação através de testes automatizados.

---

### 🧬 Arquitetura do Sistema
O projeto está dividido em módulos independentes para garantir a manutenibilidade e escalabilidade:

* **Motor de Pesquisa:** Implementa algoritmos de força bruta otimizada para encontrar voos diretos e com até 2 escalas.
* **Cálculo Geodésico:** Utiliza a **Fórmula de Haversine** para determinar a distância real entre coordenadas geográficas, considerando a curvatura da Terra (distância ortodrómica).
* **Gestão de Memória:** Estrutura de dados baseada em **Listas Ligadas Dinâmicas**, com alocação via `calloc` para garantir memória limpa e 0 leaks.



---

### 🛠️ Especificações Técnicas
Para garantir a qualidade industrial do código, o projeto segue normas rigorosas de desenvolvimento:

| Característica | Detalhe |
| :--- | :--- |
| **Linguagem** | C (Padrão GNU99) |
| **Segurança** | Verificação total com **Valgrind Memcheck** |
| **Integração** | CI/CD via **GitHub Actions** |
| **Compilação** | Automação via **Makefile** profissional |

---

### 🚀 Funcionalidades Principais
1. **Carregamento Dinâmico:** Leitura e parsing de ficheiros `.txt` para aeroportos e rotas.
2. **Validação Automática:** Verificação de códigos IATA (3 caracteres), coordenadas e consistência de rotas.
3. **Cálculo de Itinerários:**
    * `./rotas2024 -L 0`: Pesquisa de Voos Diretos.
    * `./rotas2024 -L 1`: Pesquisa com 1 escala intermédia.
    * `./rotas2024 -L 2`: Pesquisa complexa com 2 escalas (sem ciclos).
4. **Filtros Avançados:** Restrição por tempo de espera em escala e cálculo de distância acumulada.

---

### 📖 Como navegar nesta Wiki?
Utilize a barra lateral (ou os links abaixo) para aceder às secções detalhadas:
* [Guia de Instalação e Compilação](Guia-de-Instalação)
* [Manual de Comandos e Exemplos](Manual-de-Comandos)
* [Formatos de Ficheiros de Dados](Formatos-de-Ficheiros)

---
*Este projeto foi validado em ambiente Linux (Ubuntu Latest) e certificado com 0 erros de memória pelo Valgrind.*