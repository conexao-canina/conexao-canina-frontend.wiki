# 🐾 Documentação do Frontend - Conexão Canina

Esta é a documentação do frontend da aplicação de encontro de cães, desenvolvida com React. A interface do usuário permite interagir com a API de backend para gerenciar perfis de cães, fotos e históricos de saúde, além de fornecer funcionalidades de autenticação e autorização para usuários.

## 🏛️ Estrutura do Projeto

- **Linguagem:** JavaScript (ES6+)
- **Framework:** React
- **Gerenciador de Pacotes:** npm (ou yarn)
- **Routing:** React Router
- **State Management:** Context API (ou Redux, se aplicável)
- **Autenticação:** Firebase Authentication (ou outra solução de autenticação)

## 🔗 Estrutura de Componentes

| Componente      | Descrição                                                                                   |
|------------------|---------------------------------------------------------------------------------------------|
| `UserPage`       | Página principal do usuário, onde é possível visualizar e gerenciar os perfis dos cães.    |
| `CreateProfile`  | Componente para o cadastro de um novo perfil de cão, com formulário para entrada de dados.  |
| `DogDetails`     | Exibe detalhes completos sobre um cão selecionado, incluindo histórico de saúde e fotos.   |
| `PhotoGallery`   | Componente que exibe uma galeria de fotos do cão.                                          |
| `HealthHistory`  | Exibe o histórico de saúde do cão, permitindo a adição e edição de registros.              |
| `Auth`           | Componente de autenticação, gerenciando login, registro e logout de usuários.              |
| `LikeButton`     | Botão para curtir perfis de cães, que incrementa a contagem de 'likes'.                    |

## 📦 Estrutura de Rotas

As rotas do aplicativo são gerenciadas pelo React Router, com as seguintes definições:

| Método    | Endpoint            | Componente            | Descrição                                                   |
|-----------|---------------------|-----------------------|-------------------------------------------------------------|
| `GET`     | `/`                 | `UserPage`            | Página inicial que lista os cães cadastrados.               |
| `POST`    | `/create`           | `CreateProfile`       | Página para criar um novo perfil de cão.                    |
| `GET`     | `/dog/:id`          | `DogDetails`          | Exibe detalhes de um cão específico.                         |
| `GET`     | `/gallery/:id`      | `PhotoGallery`        | Mostra todas as fotos de um cão.                            |
| `GET`     | `/health/:id`       | `HealthHistory`       | Exibe o histórico de saúde de um cão.                       |
| `GET`     | `/login`            | `Auth`                | Página de login e registro de usuários.                     |

## 🔐 Estrutura de Autenticação

A autenticação no frontend é gerenciada através do Firebase Authentication. Todos os componentes que requerem a confirmação de identidade do usuário fazem uso do contexto de autenticação para verificar se o usuário está logado e, se necessário, redirecioná-lo para a página de login.

### Exemplo de uso do contexto de autenticação

Para utilizar o contexto de autenticação, envolva seu aplicativo com o `AuthProvider`:

```javascript
import { AuthProvider } from './context/AuthContext';

function App() {
  return (
    <AuthProvider>
      <Router>
        {/* Suas rotas aqui */}
      </Router>
    </AuthProvider>
  );
}
