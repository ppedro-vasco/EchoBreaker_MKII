# EchoBreaker MK II - Quebrando Bolhas de Filtro

Aplicação web que mede a diversidade do histórico de vídeos de um usuário no YouTube e sugere conteúdo fora das categorias que ele mais consome, para reduzir o efeito de câmara de eco.

É a evolução do [EchoBreaker MK I](https://github.com/ppedro-vasco/EchoBreaker_MKI), agora com banco de dados, autenticação, coleta agendada e interface própria.

## 🚀 Funcionalidades
- **Diagnóstico de bolha:** calcula a **entropia de Shannon** sobre as categorias do histórico e classifica a bolha como Alta (< 1,5), Média (< 2,5) ou Baixa.
- **Recomendação por exclusão:** sorteia vídeos do banco fora das categorias que passam de 15% do histórico e com menos de 40 minutos.
- **Coleta agendada:** o `APScheduler` busca vídeos no YouTube (via `yt-dlp`) ao iniciar o backend e a cada 12 horas.
- **Conversor de histórico:** transforma um `.txt` com URLs do YouTube no JSON usado na análise (processa até 50 URLs por vez).
- **Contas de usuário:** login por sessão, senha armazenada como hash e histórico dos diagnósticos salvo no banco.

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U[Navegador<br/>React + Vite] -->|/api| F[Flask<br/>rotas]
    F --> S[Serviços<br/>bolha, recomendação, conversão]
    S --> DB[(SQLite)]
    A[APScheduler] --> S
    S -->|yt-dlp| Y[YouTube]
```

## 🛠️ Tecnologias
- **Backend:** Python, Flask, Flask-Login, SQLAlchemy, Flask-Migrate.
- **Coleta:** APScheduler, yt-dlp.
- **Dados:** SQLite (a URL do banco pode ser trocada por `DATABASE_URL`).
- **Frontend:** React, Vite, Tailwind CSS, Recharts.

## 🔧 Como Rodar

### 1. Backend (porta 5000)
```bash
git clone https://github.com/ppedro-vasco/EchoBreaker_MKII.git
cd EchoBreaker_MKII/backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
flask --app run db upgrade      # cria o banco SQLite
python run.py
```

Variáveis de ambiente opcionais: `SECRET_KEY` (defina fora do desenvolvimento local) e `DATABASE_URL`.

### 2. Criar um usuário
A interface só tem tela de login. Com o backend rodando, em outro terminal na raiz do projeto (com o mesmo ambiente virtual):

```bash
python scripts/test_auth_flow.py
```

O script cadastra o usuário de teste cujo e-mail e senha estão no próprio arquivo. Para outro usuário, envie um `POST /api/auth/register` com `username`, `email` e `password`.

### 3. Frontend (porta 5173)
```bash
cd frontend
npm install
npm run dev
```

O Vite encaminha as chamadas `/api` para `http://127.0.0.1:5000`.

### 4. Usar
1. Em `/converter`, envie o `.txt` com as URLs. O JSON é salvo em `scripts/data/`.
2. No dashboard, envie esse JSON para ver a entropia, as categorias e as sugestões.

## ✅ O que foi verificado
Com o YouTube simulado: criação do banco, cadastro, login, coleta, análise e recomendação fora da categoria dominante. O frontend compila (`npm run build`). A busca real no YouTube não foi exercitada nessa verificação.

## ⚠️ Limitações
- Não há testes automatizados; os arquivos em `scripts/test_*.py` são roteiros manuais.
- Vídeos coletados antes do mapeamento de categorias ficaram com `category_id = 0` no banco local e não são filtrados corretamente.
- `run.py` sobe em modo debug, adequado apenas para desenvolvimento.
