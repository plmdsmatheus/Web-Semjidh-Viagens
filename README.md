# SEMJIDH Viagens

Sistema web para **solicitar, organizar e acompanhar as viagens institucionais** da SEMJIDH (Secretaria de Estado das Mulheres, da Juventude, da Igualdade Racial e dos Direitos Humanos do Rio Grande do Norte).

Os setores da secretaria fazem a solicitação por um formulário, e a equipe responsável pelo transporte vê todos os pedidos num só lugar, designa motorista e veículo e acompanha cada viagem até o retorno. O motorista é avisado por e-mail quando é escalado ou quando a viagem é cancelada.

## Funcionalidades

**Para os setores (sem login)**
- Formulário de solicitação de viagem: setor, solicitante, destino, local de partida, datas e horários de ida e volta, servidores que vão viajar, tipo de veículo (carro de 4 ou 6 lugares, ou ônibus) e número do processo, se houver

**Para a equipe de transporte (com login)**
- Lista de viagens ordenada por data, com paginação e status (*Pendente → Atribuída → Concluída*)
- Designação de **motorista**, que dispara um **e-mail automático** com destino, datas e solicitante
- Designação do **carro** da frota usado na viagem
- Registro do **horário real de retorno**
- Cancelamento de viagem com **aviso por e-mail** ao motorista designado
- Cadastro de motoristas e de carros (marca, modelo e placa)
- **Exportação das viagens em CSV**, para relatórios e prestação de contas

## Stack

| Camada | Tecnologias |
|---|---|
| Backend | Python, Django 5.1 (monolito com templates) |
| Frontend | Templates do Django, Bootstrap 5, django-widget-tweaks |
| Banco | PostgreSQL via `dj-database-url` |
| E-mail | SMTP do Gmail (`send_mail` do Django) |
| Deploy | Gunicorn + WhiteNoise para os arquivos estáticos |
| Configuração | `django-environ` (variáveis lidas de um `.env`) |

## Modelo de dados

```
Motorista (nome, e-mail) ◀──┐
                            │ designado para
Viagem ─────────────────────┤
  setor, solicitante,       │ usa
  destino, datas, horários, │
  servidores, veículo,      ▼
  processo, status      Carro (marca, modelo, placa)
```

## Como rodar

**Pré-requisitos:** Python 3.10+ e um PostgreSQL (ou SQLite para testar localmente).

```bash
git clone https://github.com/plmdsmatheus/Web-Semjidh-Viagens.git
cd Web-Semjidh-Viagens/semjidhapp

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Crie um arquivo `.env` em `semjidhapp/semjidhapp/` (mesma pasta do `settings.py`):

```env
SECRET_KEY=uma-chave-longa-e-aleatoria
DEBUG=True
DATABASE_URL=postgres://usuario:senha@localhost:5432/semjidh_viagens
# para testar sem Postgres: DATABASE_URL=sqlite:///db.sqlite3

# e-mail que avisa os motoristas (senha de app do Gmail)
EMAIL_HOST_USER=seu-email@gmail.com
EMAIL_HOST_PASSWORD=sua-senha-de-app
```

Depois:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

| Página | Endereço |
|---|---|
| Solicitar viagem | http://localhost:8000/viagens/solicitar_viagem/ |
| Área da equipe (login) | http://localhost:8000/viagens/listar_viagens/ |
| Django Admin | http://localhost:8000/admin/ |

Em produção, o script `create_superuser.py` cria o administrador a partir das variáveis `DJANGO_SUPERUSER_USERNAME`, `DJANGO_SUPERUSER_EMAIL` e `DJANGO_SUPERUSER_PASSWORD`, sem precisar de terminal interativo.

## Limitações e próximos passos

- [ ] Testes automatizados (hoje o `tests.py` está vazio)
- [ ] Envio de e-mail em segundo plano, para a tela não esperar o SMTP responder
- [ ] Perfis de acesso: hoje qualquer usuário logado pode designar, cancelar e cadastrar
- [ ] Restringir o `ALLOWED_HOSTS`, que hoje aceita qualquer domínio
- [ ] Exportação em CSV com filtro por período e por setor
