## **Metodologia de Versionamento**
Os projetos adotam um modelo de versionamento por **release**, onde cada nova versão tem sua própria branch **`master`**. Isso garante um fluxo organizado e previsível para o desenvolvimento e manutenção do código.
No fluxo de trabalho, existem **quatro tipos principais de branches**:
### **1\.** **`master (main)`**
A branch **`master`** só recebe **merges (pull requests)** das branches **`version/master`**.
*   O merge de uma **`version/master`** para a **`master`** acontece apenas quando a versão for considerada a mais estável do jogo.
### **2\.** **`version/master`**
As branches **`version/master`** centralizam o desenvolvimento de uma versão específica do projeto.
*   A primeira branch de versão (**`0.1/master`**) é criada a partir da **`master`**.
*   Cada nova **`version/master`** subsequente (ex: **`0.2/master`****,** **`0.3/master`**) é criada a partir da versão **anterior**.
*   Elas recebem **merges (pull requests)** das branches de **desenvolvimento**.
### **3\.** **`task/task_name_or_number`**
As branches **`task/task_name_or_number`** são criadas a partir da **`version/master`** correspondente e são utilizadas para o desenvolvimento de novas **features**.
*   Após os testes e aprovação, a branch é **mergeada via pull request** na **`version/master`** de origem.
*   Após o merge, a branch da task é **deletada**.
### **4\.** **`bug/bug_name_or_number`**
As branches **`bug/bug_name_or_number`** são criadas a partir da **`version/master`** correspondente e são utilizadas para **correção de bugs**.
*   Quando testada e aprovada, a branch é **mergeada via pull request** na **version/master** de origem.
*   Em casos críticos, um **bug fix** pode ser mergeado diretamente na **`master`**, garantindo que a versão estável receba a correção imediatamente.
*   Após o merge, a branch do bug é **deletada**.
* * *
## **Exemplo Prático do Fluxo de Trabalho**
1. A branch **`master`** dá origem à primeira branch de versão: **`0.1/master`**.
2. A branch **`0.1/master`** dá origem a várias branches **`task`** e **`bug`**, onde as modificações são feitas.
3. Após testes e aprovação, as **task branches** e **bug branches** são **mergeadas** na **`0.1/master`**.
4. Quando a **`0.1/master`** atinge uma quantidade suficiente de funcionalidades pré-definidas, ela dá origem à **`0.2/master`**.
5. O ciclo se repete para cada nova versão.
* * *
## **Nota sobre Versionamento**
### **Versões Beta (0.y)**
*   Qualquer versão que comece com **0** (ex: 0.1, 0.15) é considerada **experimental**.
*   Essas versões estão em desenvolvimento e podem sofrer mudanças significativas.
### **Versões Estáveis (x.y, onde x ≥ 1)**
A partir da versão **1.0**, a versão é considerada **estável** e pronta para uso em produção.
*   **x (major):** Mudanças significativas que podem alterar o funcionamento do sistema.
*   **y (minor):** Novas funcionalidades e melhorias compatíveis com versões anteriores.
### **Manutenção**
Correções de bugs e pequenos ajustes são incluídos na próxima versão **minor** disponível.
* * *
## **Observações sobre Trabalhar com Múltiplas Versões**
Normalmente, trabalhamos em **apenas uma versão por vez**, mas em alguns casos, é necessário adiantar o trabalho de uma versão futura.
### **Exemplo (Versões 1.0 e 1.1)**
*   O branch **`1.1/master`** é criado a partir da **`1.0/master`**.
*   Todo **pull request aceito** na **`1.0/master`** também é enviado para a **`1.1/master`** para garantir estabilidade.
*   **Conflitos** são sempre resolvidos na versão mais **nova**.
*   Se um **fix importante** for feito na **`1.1/master`**, ele pode ser trazido para a **`1.0/master`** via **cherry-pick**.