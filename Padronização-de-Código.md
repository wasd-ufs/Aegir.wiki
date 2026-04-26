# Padronização De Código

*   Abaixo está a padronização que todos os desenvolvedores devem seguir para escrever um código limpo, padronizado e fácil de entender:
*   **Observação:** Todos os nomes de variáveis e métodos devem estar em inglês, enquanto apenas os comentários devem estar em português.
# Classes
*   Para nome de classes, deve ser seguido o modelo de nomenclatura, **PascalCase.**
*   O nome da classe deve indicar claramente sua responsabilidade.
**Exemplo:**

```cs
public class PlayerController{}
```

### **_Classe Abstrata_**
*   Deve ser adicionado o prefixo **"Base"** ou um sufixo que indica sua natureza genérica.
**Exemplo:**

```cs
public abstract class BaseEnemy{}
public abstract class CharacterState{}
```

### **_Interface_**
*   Deve ser adicionado o prefixo "**I**".
**Exemplo:**

```cs
public interface IDamageable
{
    void TakeDamage(int amount);
}
```

###   

### **_Classe Singleton_**
*   Deve-se terminar com **"Manager"**, **"Singleton"**, **"Service"** ou **"Instance".**
**Exemplo:**

```cs
public class GameManager { }
public class AudioManager { }
```

# **Variáveis**
*   No C#, o padrão de nomenclatura para variáveis é o **camelCase**, que consiste em unir os nomes sem separadores, e cada palavra deve começar com letra maiúscula.

*   Sempre definir o tipo da variável, **Int, Float, String, Bool** etc. No entanto, para tipos mais complexos, como **Listas, Dicionários, Linq.** A utilização do **var** é permitida.

*   Variáveis a nível de métodos, são escritas sem o underscore (\_), o mesmo só pode ser utilizado a nível de classe.

### **_Sobre utilizar var_**
*   Usar **nomes de variáveis descritivos** para indicar o que a variável representa

```cs
var enemyList = new List<Enemy>();
var playerDictionary = new Dictionary<int,Player>();
```

### **_Nomes Autoexplicativos_**
*   Escolha nomes que descrevam claramente o propósito da variável. Evite abreviações
**Evitar:**

```cs
int hp;
string txt;
```

**Correto:**

```cs
int healthPoints;
string playerNameText;
```

### **_Estilo camelCase para variáveis_**
*   Use o formato **camelCase** para variáveis locais e privadas.
*   A primeira letra é minúscula, e cada palavra subsequente começa com maiúscula.

```cpp
private int _playerScore;
private float _movementSpeed;
```

### **_Prefixos para Identificar Escopo_**
*   Adicione prefixos para distinguir o escopo das variáveis:
**Locais:** Sem prefixo
**Privadas:** Use **\_** (underscore)
**Públicas:** Evite prefixos para variáveis públicas, e prefira torná-las **propriedades.**

```cs
public int Health {get; private set;}

private int _health;
private string _playerName;
```

### **_Use Substantivos para Variáveis_**
*   Use substantivos para variáveis, pois representam **dados** ou **propriedades**.
**Exemplo:**

```cs
private float _attackSpeed;
private string _enemyName;
```

### **_Use Adjetivos para Booleans_**
*   Para variáveis booleanas, use nomes que indiquem claramente seu estado. Prefira prefixos como **is, has, can,** ou**, should.**
**Exemplo:**

```cs
private bool _isGrounded;
private bool _hasKey;
private bool _canAttack;
```

### **_Use "Manager" ou "Controller" para Objetos Globais_**
*   Para objetos de controle global no jogo, adicione sufixos como **Manager, System** ou **Controller.**
**Exemplo:**

```cs
public GameManager GameManager {get; private set;};
public AudioController AudioController {get; private set;};
```

Evite usar **Script** no nome, pois isso é redundante.

### **_Nomeação de Variáveis no Inspector_**
*   Para variáveis configuráveis no **Inspector**, use **\[SerializeField\]** e nomes descritivos.
**Exemplo:**

```cs
[SerializeField] private float _jumpForce;
[SerializeField] private GameObject _playerModel;
```

### **_Vetores e Transforms_**
*   Siga padrões consistentes para vetores e transformações:
Para **Vector3**, use nomes que descrevam seu propósito:

```cs
private Vector3 _playerPosition;
private Vector3 _movementDirection;
```

Para **Transform**, prefira nomes autoexplicativos:

```cs
private Transform _cameraTransform;
private Transform _enemySpawnPoint;
```

### **_Convenções de Nomenclatura para Eventos_**
*   Para eventos, use o prefixo **On** para indicar o disparo de um evento.
**Exemplo:**

```cs
public event Action OnPlayerDeath;
public event Action<int> OnScoreChanged;
```

### **_Prefixos e Sufixos para Identificação_**
**Min, Max:** Para limites:

```cs
private int _minHealth;
private int _maxHealth;
```

**Prefab, Instance:** Para instâncias e prefabs:

```cs
private GameObject _enemyPrefab;
private GameObject _enemyInstance;
```

### **_Constantes e Enums_**
Use **ALL\_CAPS** para constantes:

```cs
private const int MAX_HEALTH = 100;
```

Para **Enums**, use PascalCase e nomes descritivos:

```cs
public enum GameState {Playing, Paused, GameOver};
```

### **_Arrays e Listas_**
*   Adicione sufixos como **Array** ou **List** para diferenciar coleções de elementos:
**Exemplo:**

```cs
private GameObject[] _enemyPrefabsArray;
private List<GameObject> _activeEnemiesList;
```

# **Métodos**
*   Para nomes de **métodos** e propriedades, deve-se usar o padrão **PascalCase**.
*   Evite métodos com mais de 4 níveis de endentação
*   Evite criar métodos que possuam mais de uma utilidade
*   Todos os métodos/atributos devem ter sua acessibilidade declarada

###  **Use Verbos ou Frases de Ação**
*   Métodos devem ser nomeados com **verbos** ou **frases que indicam ações**. Isso reflete que métodos executam algo.
**Exemplos:**
*   **MovePlayer()**
*   **TakeDamage()**
*   **CalculateScore()**

### **Use PascalCase**
*   Os nomes dos métodos devem seguir o formato PascalCase, onde cada palavra começa com uma letra maiúscula.
**Exemplo:**

```cs
public void MovePlayer(){}
public void CollectItem(){}
```

### **Métodos Assíncronos**
*   Para métodos assíncronos (com **async**), use o sufixo **"Async"** para indicar que ele executa tarefas assíncronas.
**Exemplo:**

```cs
public async Task LoadLevelAsync(){}
public async Task FetchPlayerDataAsync(){}
```

### **Métodos de Manipulação de Dados**
*   Use verbos específicos para manipulação de dados, como:
*   **"Add"**, **"Remove"**, **"Update"**, **"Delete"**.
**Exemplo:**

```cs
public void AddScore(int points){};
public void RemoveEnemy(GameObject enemy){};
public void UpdatePlayerStats(){};
public void DeleteSaveFile(){};
```

### **Métodos Booleanos Devem Indicar Condições**
*   Métodos que retornam valores booleanos devem começar com **"Is"**, **"Has"**, **"Can"** ou **"Should"**. Isso deixa claro que o método verifica uma condição.
**Exemplo:**

```cs
public bool IsGrounded(){}
public bool HasKey(){}
public bool CanAttack(){}
```