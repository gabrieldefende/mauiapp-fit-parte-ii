# MauiAppFit — Parte II

Aplicativo de **controle de atividades físicas** desenvolvido em **.NET MAUI**, com persistência local em **SQLite** e padrão **MVVM**.

## Sobre o aplicativo

O MauiAppFit permite cadastrar exercícios realizados (descrição, data, peso utilizado e observações), listar todas as atividades, buscar por texto, editar registros existentes e excluir com confirmação.

### Telas (navegação por abas)

| Aba | Tela | Função |
|-----|------|--------|
| Nova Atividade | `CadastroAtividade` | Inserir ou editar uma atividade |
| Minhas Atividades | `ListaAtividades` | Listar, buscar, atualizar e excluir |
| Sobre | `Sobre` | Informações sobre o aplicativo |

### Funcionalidades

- CRUD completo de atividades com **SQLite**
- Busca em tempo real com `SearchBar`
- Atualização da lista com `RefreshView` (pull to refresh)
- Edição via navegação com parâmetros (`QueryProperty`)
- Exclusão com gesto de swipe ou menu de contexto
- Padrão **MVVM** com `ViewModel`, `ICommand` e `INotifyPropertyChanged`

### Estrutura do projeto

```
MauiAppFit/
├── Models/
│   └── Atividade.cs
├── ViewModels/
│   ├── CadastroAtividadeViewModel.cs
│   └── ListaAtividadesViewModel.cs
├── Views/
│   ├── CadastroAtividade.xaml(.cs)
│   ├── ListaAtividades.xaml(.cs)
│   └── Sobre.xaml(.cs)
├── Helpers/
│   └── SQLiteDatabaseHelper.cs
├── App.xaml(.cs)               # Singleton do banco de dados
├── AppShell.xaml(.cs)          # TabBar com ícones
└── MauiProgram.cs
```

## Tecnologias utilizadas

- .NET MAUI (.NET 10)
- **SQLite** (`sqlite-net-pcl`) para persistência local
- **MVVM**: ViewModels, Commands e Data Binding
- `ObservableCollection<T>` para listas reativas
- Shell `TabBar` com rotas e deep linking
- `[QueryProperty]` para receber parâmetros na navegação

## Como compilar e executar

### Pré-requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- Workload MAUI: `dotnet workload install maui`
- Visual Studio 2022 com suporte a MAUI

### Comandos

```bash
# Compilar
dotnet build MauiAppFit.slnx

# Executar no Windows
dotnet run --project MauiAppFit/MauiAppFit.csproj -f net10.0-windows10.0.19041.0

# Executar no Android
dotnet build MauiAppFit/MauiAppFit.csproj -t:Run -f net10.0-android
```

No Visual Studio, abra `MauiAppFit.slnx`, selecione o alvo e pressione **F5**.

## Conteúdos aprendidos

- Persistência de dados local com **SQLite** no MAUI
- Implementação de **CRUD assíncrono** (`async/await`) com `sqlite-net-pcl`
- Padrão arquitetural **MVVM**: separação entre View, ViewModel e Model
- Uso de `ICommand`, `RelayCommand` e `INotifyPropertyChanged`
- Data Binding bidirecional entre XAML e ViewModels
- Navegação com **Shell TabBar** e ícones personalizados nas abas
- Passagem de parâmetros entre telas com `QueryProperty` e query strings
- `ObservableCollection` para atualização automática da interface
- Componentes de lista: `CollectionView`, `SearchBar` e `RefreshView`
- Singleton para acesso centralizado ao banco (`App.Database`)
