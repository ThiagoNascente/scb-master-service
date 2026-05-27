### 1. Dependências e Configuração Inicial

Você precisará apenas do Python instalado e do Django. Abra o terminal integrado do seu editor (como o VS Code) e siga os passos:

```bash
# Crie e ative um ambiente virtual (recomendado)
python -m venv venv
# No Windows: venv\Scripts\activate
# No Linux/Mac: source venv/bin/activate

# Instale o Django
pip install django

# Crie o projeto e o app
django-admin startproject core_project .
python manage.py startapp game_dashboard

```

No arquivo `core_project/settings.py`, adicione seu novo app em `INSTALLED_APPS` e configure o redirecionamento de login:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'game_dashboard', # Seu app aqui
]

LOGIN_REDIRECT_URL = 'dashboard'
LOGOUT_REDIRECT_URL = 'login'
LOGIN_URL = 'login'

```

---

### 2. Organização dos Diretórios

Sua estrutura final de pastas ficará assim:

```text
meu_projeto/
├── core_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py        <- Roteamento principal
│   └── wsgi.py
├── game_dashboard/
│   ├── migrations/
│   ├── templates/
│   │   ├── base.html         <- Layout base
│   │   ├── login.html        <- Tela 1
│   │   ├── register.html     <- Tela 2
│   │   ├── dashboard.html    <- Tela 3
│   │   └── settings.html     <- Tela 4
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── models.py      <- Modelos de dados (Vitórias)
│   ├── urls.py        <- Rotas do app
│   └── views.py       <- Lógica das telas
├── manage.py
└── venv/
```

---

### 3. Implementação do Backend (MVT)

#### A. O Modelo (Database)

Para armazenar as vitórias vinculadas ao usuário, vamos criar um modelo simples em `game_dashboard/models.py`. O Django já gerencia a tabela de usuários (senhas hasheadas, nomes, etc).

```python
from django.db import models
from django.contrib.auth.models import User

class PlayerStats(models.Model): # <-- Correção feita aqui (de models.fields para models.Model)
    user = models.OneToOneField(User, on_delete=models.CASCADE, related_name='stats')
    vitorias_duelo = models.IntegerField(default=0)
    vitorias_asteroides = models.IntegerField(default=0)
    vitorias_batalha = models.IntegerField(default=0)

    def __str__(self):
        return f"Stats de {self.user.username}"
```

*(Lembre-se de rodar `python manage.py makemigrations` e `python manage.py migrate` após criar o modelo).*

#### B. As Views (Lógica)

Em `game_dashboard/views.py`, criaremos a lógica de registro e o dashboard. O Login e a Troca de Senha usarão as views nativas do Django.

```python
from django.shortcuts import render, redirect
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.decorators import login_required
from .models import PlayerStats

def register(request):
    if request.method == 'POST':
        form = UserCreationForm(request.POST)
        if form.is_valid():
            user = form.save()
            # Cria os status zerados para o novo usuário
            PlayerStats.objects.create(user=user)
            return redirect('login')
    else:
        form = UserCreationForm()
    return render(request, 'register.html', {'form': form})

@login_required
def dashboard(request):
    # Pega os status do usuário logado. Se não existir, cria na hora.
    stats, created = PlayerStats.objects.get_or_create(user=request.user)
    return render(request, 'dashboard.html', {'stats': stats})

```

#### C. As Rotas (URLs)

Crie o arquivo `game_dashboard/urls.py` para mapear as telas:

```python
from django.urls import path
from django.contrib.auth import views as auth_views
from . import views

urlpatterns = [
    path('login/', auth_views.LoginView.as_view(template_name='login.html'), name='login'),
    path('logout/', auth_views.LogoutView.as_view(), name='logout'),
    path('register/', views.register, name='register'),
    path('', views.dashboard, name='dashboard'),
    path('settings/', auth_views.PasswordChangeView.as_view(template_name='settings.html', success_url='/'), name='settings'),
]

```

No arquivo principal `core_project/urls.py`, inclua as rotas do app:

```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('game_dashboard.urls')),
]

```

---

### 4. Implementação das Telas (Templates)

Crie a pasta `templates` dentro de `game_dashboard`. Para evitar repetição, recomendo um `base.html` simples, mas focaremos aqui no código exato das suas 4 telas.

**1. `login.html` (Tela de Login)**

```html
<div style="max-width: 400px; margin: auto; text-align: center; padding-top: 50px;">
    <h2>Login no Sistema</h2>
    <form method="post">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit" style="padding: 10px 20px;">Logar</button>
    </form>
    <br>
    <p>Não tem conta?</p>
    <a href="{% url 'register' %}">
        <button style="padding: 10px 20px;">Registrar Novo Usuário</button>
    </a>
</div>

```

**2. `register.html` (Tela de Registro)**
O `UserCreationForm` do Django já lida com "Username", "Password" e "Password confirmation" automaticamente.

```html
<div style="max-width: 400px; margin: auto; text-align: center; padding-top: 50px;">
    <h2>Registrar Novo Usuário</h2>
    <form method="post">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit" style="padding: 10px 20px;">Registrar</button>
    </form>
    <br>
    <p>Já possui conta?</p>
    <a href="{% url 'login' %}">
        <button style="padding: 10px 20px;">Ir para Login</button>
    </a>
</div>

```

**3. `dashboard.html` (Dashboard do Serviço)**
Exibe o nome do usuário como boa prática, o botão de configurações e os três quadros de jogos.

```html
<div style="max-width: 800px; margin: auto; padding-top: 30px;">
    <div style="display: flex; justify-content: space-between; align-items: center;">
        <h2>Bem-vindo, {{ user.username }}!</h2>
        
        <a href="{% url 'settings' %}">
            <button style="padding: 10px;">⚙️ Configurações</button>
        </a>
    </div>
    <hr>

    <div style="display: flex; gap: 20px; justify-content: center; margin-top: 40px;">
        <div style="border: 1px solid #ccc; padding: 20px; text-align: center; cursor: pointer;" onclick="iniciarServico('duelo')">
            <h3>Duelo 1v1</h3>
            <p>Número de vitórias: {{ stats.vitorias_duelo }}</p>
        </div>

        <div style="border: 1px solid #ccc; padding: 20px; text-align: center; cursor: pointer;" onclick="iniciarServico('asteroides')">
            <h3>Sobrevivência no cinturão de asteróides</h3>
            <p>Número de vitórias: {{ stats.vitorias_asteroides }}</p>
        </div>

        <div style="border: 1px solid #ccc; padding: 20px; text-align: center; cursor: pointer;" onclick="iniciarServico('batalha')">
            <h3>Batalha final</h3>
            <p>Número de vitórias: {{ stats.vitorias_batalha }}</p>
        </div>
    </div>
</div>

<script>
// Exemplo de como interceptar o clique no quadro
function iniciarServico(tipo) {
    console.log("Iniciando serviço: " + tipo);
    // Aqui entra a lógica de linkagem (veja o tópico 5)
}
</script>

```

**4. `settings.html` (Tela de Configurações)**
O Django cuida de verificar se a senha antiga está correta e aplicar a nova.

```html
<div style="max-width: 400px; margin: auto; text-align: center; padding-top: 50px;">
    <h2>Configurações do Usuário</h2>
    <p>Alterar senha de: <strong>{{ user.username }}</strong></p>
    
    <form method="post">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit" style="padding: 10px 20px;">Salvar Nova Senha</button>
    </form>
    <br>
    <a href="{% url 'dashboard' %}">Voltar ao Dashboard</a>
</div>

```

---

### 5. Como rodar tudo isso

Com os arquivos no lugar, execute os comandos abaixo no terminal:

1. `python manage.py makemigrations` (Prepara a criação das tabelas do banco)
2. `python manage.py migrate` (Aplica a criação das tabelas de autenticação e seus stats)
3. `python manage.py runserver` (Sobe a aplicação)

Acesse `http://127.0.0.1:8000/` no seu navegador. O sistema irá redirecionar para a tela de login.
