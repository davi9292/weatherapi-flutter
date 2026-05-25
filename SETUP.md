# Aplicativo de Previsão do Tempo - OpenWeather API

## ✅ O que foi desenvolvido

O aplicativo atende todos os requisitos solicitados:

### 1. Interface de Busca ✓
- Campo de texto (TextField) para o usuário digitar o nome de uma cidade
- Ícone decorativo de localização
- Botão "Buscar Clima" para disparar a consulta
- Possibilidade de limpar o campo com um botão "X"
- Suporte a buscar pressionando Enter no teclado

### 2. Gerenciamento de Estados ✓
- **Indicador de Carregamento**: Exibe um CircularProgressIndicator enquanto aguarda resposta do servidor
- **Mensagens de Erro Amigáveis**: 
  - Erro 404 (cidade não encontrada)
  - Erro de conexão (sem internet)
  - Erro de timeout
  - Validação quando nenhuma cidade é digitada

### 3. Exibição dos Dados Climáticos ✓
- Nome da cidade
- Temperatura em Graus Celsius (°C)
- Umidade do ar (%)
- Descrição do clima em português
- Ícone gráfico correspondente ao clima (fornecido pela API)

### 4. Design e Experiência
- Interface responsiva com tema Material Design 3
- Gradiente visual agradável para exibição dos dados
- Tratamento de erros com cores distintivas (vermelho para erro)
- Layout em SingleChildScrollView para melhor visualização em telas menores

## 🔑 Configuração da Chave da API

Para que o aplicativo funcione, você precisa:

1. **Obter uma chave da API OpenWeather**:
   - Acesse https://openweathermap.org/api
   - Crie uma conta (gratuita)
   - Gere uma API Key
   - Copie a chave

2. **Inserir a chave no código**:
   - Abra o arquivo `lib/main.dart`
   - Procure por: `final String _apiKey = 'INSIRA_SUA_CHAVE_API_AQUI';`
   - Substitua `'INSIRA_SUA_CHAVE_API_AQUI'` pela sua chave. Exemplo:
     ```dart
     final String _apiKey = '5d4fb5b93d4af21d66a2948710284366'; // Exemplo (não funcional)
     ```

3. **Salve o arquivo** (Ctrl+S)

4. **Hot reload**: Pressione `R` no terminal ou clique no botão de reload no VS Code

## 🚀 Como executar

### Opção 1: Via Terminal
```bash
cd "c:\Users\54050682842\Desktop\Atividades_Senai\Flutter\weatherapi\weatherapi"
flutter run
```

### Opção 2: Via VS Code
1. Abra a pasta do projeto em VS Code
2. Execute o comando: `Ctrl+Shift+D` (Debug)
3. Ou use o menu Run > Run Without Debugging

## 📋 Estrutura do Código

### Classes Principais

**WeatherData**: Modelo que representa os dados do clima
- `city`: Nome da cidade
- `temperature`: Temperatura em °C
- `humidity`: Umidade em %
- `description`: Descrição do clima
- `icon`: Código do ícone da API

**_MyHomePageState**: Widget stateful que gerencia:
- Estado de carregamento (`_isLoading`)
- Mensagens de erro (`_errorMessage`)
- Dados do clima (`_weatherData`)
- Requisições HTTP

### Métodos Importantes

**_searchWeather()**: 
- Valida a entrada do usuário
- Faz a requisição HTTP para a API OpenWeather
- Trata os erros (404, timeout, conexão)
- Atualiza o estado com os dados recebidos

**_getWeatherIconUrl()**: 
- Constrói a URL do ícone do clima a partir do código fornecido pela API

## 🌍 Endpoint da API Utilizado

```
https://api.openweathermap.org/data/2.5/weather?q={CIDADE}&appid={API_KEY}&units=metric&lang=pt_br
```

**Parâmetros**:
- `q`: Nome da cidade
- `appid`: Sua chave da API
- `units=metric`: Retorna temperatura em Celsius
- `lang=pt_br`: Textos em português brasileiro

## 📦 Dependências

- `http: ^1.1.0`: Para fazer requisições HTTP

## 🎨 Cores e Tema

- **Cor Primária**: Azul (#0066FF)
- **Tema**: Material Design 3
- **Gradiente dos Dados**: Azul claro para azul escuro

## ⚠️ Tratamento de Erros

O aplicativo trata:
- ❌ Cidade não encontrada (404)
- ❌ Sem conexão com internet
- ❌ Timeout de conexão (10 segundos)
- ❌ Campo vazio
- ❌ Erros genéricos do servidor

## 💡 Dicas

1. **Hot Reload**: Use `R` no terminal para recarregar sem perder estado
2. **Hot Restart**: Use `Shift+R` para reiniciar completamente
3. **Debug**: Use `flutter run -v` para ver logs detalhados
4. **Testes**: Experimente com cidades como: São Paulo, Rio de Janeiro, Brasília, Salvador

## 🎯 Próximas Melhorias (Opcional)

- Adicionar previsão de 5 dias
- Salvar cidades favoritas
- Mostrar mais dados (pressão, velocidade do vento)
- Usar geolocalização automática
- Adicionar tema escuro/claro
- Animações na transição de dados

---

**Status**: ✅ Pronto para uso
**Data**: Maio 2026
**Desenvolvido com**: Flutter + Dart
