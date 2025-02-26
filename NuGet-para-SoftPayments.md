# Configuração do NuGet para SoftPayments

## Objetivo ##

Orientar a configuração e automação do processo de publicação de pacotes NuGet. Após definir corretamente a fonte do NuGet e ajustar o script do PowerShell conforme necessário, a execução do comando `deploy.ps1` será suficiente para empacotar e publicar automaticamente os pacotes, tornando-os disponíveis no **NuGet Package Manager**.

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

# Script PowerShell para Geração e Publicação de Pacotes NuGet

## Introdução

Este documento descreve o funcionamento do script PowerShell utilizado para gerar e publicar pacotes NuGet para os projetos da SoftPayments. O script automatiza a criação e distribuição dos pacotes, evitando a necessidade de configurar cada projeto individualmente.

## Código Completo

Criar o ficheiro `deploy.ps1`

```powershell
# Base directory for all projects
$baseDir = "D:/GIT - Projects/SoftPaymentsMiddleware"

# Define common package metadata
$version = "1.0.0"
$authors = "Mobile Payments"
$company = "SoftPayments"
$packageOutputPath = "bin/Release"

# Store errors
$errors = @()

# Function to process a single project
function Process-Project {
    param (
        [string]$packageId,
        [string]$description
    )

    try {
        Write-Host "`nProcessing project: $packageId" -ForegroundColor Cyan

        # Move to project directory
        $projectDir = "$baseDir/$packageId"
        Set-Location -Path $projectDir

        # Run dotnet pack with metadata dynamically
        Write-Host "Packing $packageId..."
        dotnet pack -c Release /p:Version=$version /p:Authors="$authors" /p:Company="$company" /p:Description="$description" /p:PackageOutputPath="$packageOutputPath" -noConLog
        if ($LASTEXITCODE -ne 0) { throw "Failed to pack $packageId" }

        # Push the package to NuGet
        Write-Host "Pushing $packageId..."
        dotnet nuget push "$packageOutputPath/$packageId.$version.nupkg" -s "SoftPayments"
        if ($LASTEXITCODE -ne 0) { throw "Failed to push $packageId" }        

        Write-Host "$packageId completed successfully!" -ForegroundColor Green

    } catch {
        $errorMessage = "Error in $packageId $_"
        Write-Host $errorMessage -ForegroundColor Red
        $errors += $errorMessage
    }
}

# Process each project explicitly
Process-Project "SoftPayments.Utils.JWT" "Utility library for JWT."
Process-Project "SoftPayments.Constants" "Global constants for SoftPayments projects."
Process-Project "SoftPayments.Exceptions" "Exceptions library for multiple services."
Process-Project "SoftPayments.CrossCuttingUtils" "Cross-cutting utilities for multiple services."
Process-Project "SoftPayments.Log" "Logging library for SoftPayments applications."
Process-Project "SoftPayments.Data" "Data library for SoftPayments applications."

# Display all errors at the end
if ($errors.Count -gt 0) {
    Write-Host "`n==== ERROR SUMMARY ====" -ForegroundColor Yellow
    $errors | ForEach-Object { Write-Host $_ -ForegroundColor Red }
    exit 1
} else {
    Write-Host "`nAll projects processed successfully!" -ForegroundColor Green
}
```

## Explicação

### Caminho Base do Projeto

O diretório onde estão localizados todos os projetos que serão empacotados:

```powershell
$baseDir = "D:/GIT - Projects/SoftPaymentsMiddleware"
```

Este caminho define onde estão armazenados os projetos. Cada pacote será processado dentro desse diretório.

### Definição de Metadados

Os metadados do pacote são configurados uma única vez no script, evitando que sejam repetidos dentro de cada projeto individualmente:

```powershell
$version = "1.0.0"
$authors = "Mobile Payments"
$company = "SoftPayments"
```

Essas informações serão usadas na criação de cada pacote NuGet.

### Função de Processamento

A função `Process-Project` é responsável por gerar e publicar cada pacote:

```powershell
function Process-Project { param ([string]$packageId, [string]$description) }
```

Essa função recebe dois parâmetros:

- `packageId`: O nome do projeto que será empacotado.
- `description`: Uma descrição que será utilizada no NuGet Package Manager.

### Criação do Pacote NuGet

O comando abaixo gera o pacote NuGet para cada projeto:

```powershell
dotnet pack -c Release
```

Isso cria um arquivo `.nupkg` com as informações definidas anteriormente.

### Publicação do Pacote NuGet

Após a criação, o pacote é enviado para o repositório NuGet configurado:

```powershell
dotnet nuget push "$packageOutputPath/$packageId.$version.nupkg" -s "SoftPayments"
```

O pacote gerado é empurrado para o repositório `SoftPayments`, garantindo que fique acessível para os demais desenvolvedores.

### Chamadas da Função

Cada projeto é processado chamando a função `Process-Project` com seu nome e descrição:

```powershell
Process-Project "SoftPayments.Utils.JWT" "Utility library for JWT."
```

O `packageId` deve estar exatamente como definido no arquivo `.csproj`, e a `description` é a que será exibida no NuGet Package Manager.

## Exemplo de Saída

![](https://i.imgur.com/z6JkWg3.png)

# Uso do Script `deploy.ps1`

## Introdução
Este documento fornece instruções sobre como executar o script `deploy.ps1` localizado em `D:/GIT - Projects/NUGET/`. O script automatiza o processo de deploy de pacotes NuGet.

## Execução do Script
Para executar o script, abra o PowerShell e execute o seguinte comando:

```powershell
& "D:/GIT - Projects/NUGET/deploy.ps1"
```

## Requisitos
Antes de rodar o script, verifique se os seguintes requisitos estão atendidos:
- O PowerShell está instalado e configurado corretamente.
- O caminho do script está correto e acessível.
- Todas as dependências necessárias estão instaladas.

## Processo de Execução
(O fluxo do processo será mostrado na imagem abaixo)

![](https://i.imgur.com/IhRQF7h.png)

