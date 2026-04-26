#  **Comentários para Classes**
*   Os comentários devem ser feitos em português.
*   Adicione um resumo claro no início de cada classe para descrever seu propósito e função.
*   Os comentários não obrigatórios para métodos padrões da Unity, (Awake, Start, Update, FixedUpdate, Oncollision() ,OnTriggerEnter() ,etc...)

### **Padrão de Comentário para Classes**

```cs
///<summary>
/// Controla o movimento do jogador, incluindo a logica de pulo e corrida.
///</summary>
public class PlayerMovement : MonoBehaviour
{
  ...
}
```

**Recomendações:**
*   Use ***"/// <summary>"*** para gerar documentação XML.
*   Explique o propósito da classe em 1-2 frases.
*   Descreva brevemente como a classe interage com outros componentes importantes.

### **Comentários para Métodos**
*   Comente cada método para descrever:
*   **O que faz:** Qual é sua funcionalidade principal.
*   **Parâmetros:** Explique cada parâmetro, especialmente se não for óbvio.
*   **Retorno:** Informe o tipo de valor retornado (se houver).
### **Padrão de Comentário para Métodos**

```cs
/// <summary>
/// Move o jogador em uma direção
/// </summary>
/// <param name="direction">A direção do movimento do jogador
/// <param name="speed">A velocidade de movimento
/// <author>Nome do Desenvolvedor</author>
public void Move(Vector3 direction,float speed)
{
  ...
}
```

*   Descreva o que o método faz e evite redundâncias.
*   Explique parâmetros complexos ou os que exigem contexto.
*   Use **/// <returns>** para métodos que retornam valores.

### **Use Comentários TODO e FIXME para Tarefas Pendentes:**
*   **// TODO:** Para lembretes de funcionalidade futura.
*   **// FIXME:** Para marcar trechos que precisam de correção.

```cs
// TODO: Implementar sistema de particulas para explosão
// FIXME: Corrigir a detecção de colisão ao pular
```