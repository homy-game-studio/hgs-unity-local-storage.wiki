# Introdução

`ScriptableObjects` não são "armazenáveis" nativamente, você consegue manipulá-los em entre cenas e objetos pois sua instância é mantida até que nenhum objeto esteja referenciando seu `ScriptableObject`. No editor, o valor permanece o mesmo quando você sai de PlayMode, isso causa a ilusão de que seu `ScriptableObject` irá salvar em todas as plataformas, mas isso é incorreto. Esse comportamento é apenas no Editor.

O que o `LocalStorage` faz é gerir o sistema de arquivos, basicamente ele recebe um valor no método `Storage.WriteBytes()` e salva num arquivo, isso permite gravar qualquer tipo de dado..

Para facilitar a utilização e não ficar lidando com bytes toda hora, o package possui extensões que permitem serializar determinados tipos de dados.

# Exemplo

Vamos analisar o script `User`, nele temos os dados básicos do usuário que são utilizados por toda aplicação.:

```cs
using System;
using UnityEngine;

[CreateAssetMenu(menuName = "User")]
public class User : ScriptableObject
{
  [SerializeField] string uid;
  [SerializeField] string displayName;
  [SerializeField] int coins;

  public string UID => uid;
  public string DisplayName => displayName;
  public int Coins => coins;

  public void SetUID(string uid)
  {
    this.uid = uid;
  }

  public void SetDisplayName(string displayName)
  {
    this.displayName = displayName;
  }

  public void AddCoins(int amount)
  {
    coins += amount;
  }

  public void RemoveCoins(int amount)
  {
    coins -= Math.Max(Coins - amount, 0);
  }
}

```

Para salvar os dados, primeiro precisamos isolar a camada de dados `ScriptableObject`, para isso iremos criar uma nova classe pura e adicionar as propriedades `uid`, `displayName` e `coins`.:

```cs
public class UserData
{
  public string uid { get; set; }
  public string displayName { get; set; }
  public int coins { get; set; }
}
```

> ATENÇÃO: O Objetivo desta classe é servir de "template" para transmissão de dados, então não adicione nenhuma regra de negócio aqui! Caso seja necessário, crie a regra de negocio dentro do seu proprio `ScriptableObject`.

Agora que criamos `UserData` vamos adaptar `User` para consumir os dados apartir dela.:

```cs
using System;
using UnityEngine;

[CreateAssetMenu(menuName = "User")]
public class User : ScriptableObject
{
  UserData _data = new UserData();

  public string UID => _data.uid;
  public string DisplayName => _data.displayName;
  public int Coins => _data.coins;

  public void SetUID(string uid)
  {
    _data.uid = uid;
  }

  public void SetDisplayName(string displayName)
  {
    _data.displayName = displayName;
  }

  public void AddCoins(int amount)
  {
    _data.coins += amount;
  }

  public void RemoveCoins(int amount)
  {
    _data.coins -= Math.Max(Coins - amount, 0);
  }
}
```

Como resultado deste processo, temos.:

- `User`: Gere regras de negocio do usuário;
- `UserData`: Camada de dados do usuário;

Este padrão de design é comumente utilizado em aplicações que utilizam `MVC` ou `DDD`, por facilitar o transporte da camdada de dados.V
amos utilizar o `LocalStorage` para armazenar `UserData` no disco.:

```cs
using System;
using HGS.LocalStorage;
using HGS.LocalStorage.JsonExtension;
using UnityEngine;

[CreateAssetMenu(menuName = "User")]
public class User : ScriptableObject
{
  [SerializeField] Storage storage = null;
  [SerializeField] string key = "userData";
  UserData _data = new UserData();

  public string UID => _data.uid;
  public string DisplayName => _data.displayName;
  public int Coins => _data.coins;

  public void SetUID(string uid)
  {
    _data.uid = uid;
  }

  public void SetDisplayName(string displayName)
  {
    _data.displayName = displayName;
  }

  public void AddCoins(int amount)
  {
    _data.coins += amount;
  }

  public void RemoveCoins(int amount)
  {
    _data.coins -= Math.Max(Coins - amount, 0);
  }

  public void Save()
  {
    storage.WriteObject(key, _data);
  }

  public void Load()
  {
    if (!storage.Exists(key)) return;
    _data = storage.ReadObject<UserData>(key);
  }
}
```

Note que os metodos `Save` e `Load` lidam diretamente com acamada de dados.

Você pode encontrar  exemplo completo está disponivel no menu do Uity Package Manager:

![image](https://user-images.githubusercontent.com/6765023/184224146-a153b27e-fc20-419d-9dc3-8975de411086.png)
