# Documentação: Script PowerShell para Geração e Publicação de Pacotes NuGet

## Introdução

Este documento descreve o funcionamento do script PowerShell utilizado para gerar e publicar pacotes NuGet para os projetos da SoftPayments. O script automatiza a criação e distribuição dos pacotes, evitando a necessidade de configurar cada projeto individualmente.

## Código Completo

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

