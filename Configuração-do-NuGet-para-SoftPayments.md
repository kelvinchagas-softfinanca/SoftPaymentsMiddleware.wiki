# Configuração do NuGet para SoftPayments

## Adicionando a Fonte dos Packages

Para adicionar a fonte do NuGet para os pacotes do SoftPayments, execute o seguinte comando no terminal:

```sh
dotnet nuget add source "\\sfvss1\NUGET\SoftPayments"  --name "SoftPayments" --username softfinanca\[username] --password [password] --store-password-in-clear-text
```

Substitua:
- `[username]` pelo seu nome de usuário.
- `[password]` pela sua senha.

## Arquivo Alterado

O comando acima modifica o seguinte arquivo de configuração:

**NuGet.Config** localizado em:
```
~\AppData\Roaming\NuGet
```

## Confirmação no Visual Studio

Apos executar o comando, verifique no Visual Studio se a fonte "SoftPayments" foi adicionada corretamente.

**Imagem de exemplo:**

![](https://i.imgur.com/je6EPT3.png)