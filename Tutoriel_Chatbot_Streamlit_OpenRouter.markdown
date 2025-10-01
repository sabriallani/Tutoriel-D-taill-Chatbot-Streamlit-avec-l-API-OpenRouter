# Tutoriel Détaillé : Chatbot Streamlit avec l'API OpenRouter

Ce tutoriel vous guide pour créer un **chatbot interactif** avec **Streamlit** et l'**API OpenRouter** utilisant le modèle open source **DeepSeek Chat** (gratuit). Chaque étape inclut une explication suivie du code, comme dans un panneau Canvas (texte à gauche, code à droite). Le résultat est une app web où vous tapez des messages et recevez des réponses en temps réel.

**Prérequis :**
- Python 3.8+.
- Compte gratuit sur [OpenRouter.ai](https://openrouter.ai/) (clé API via "Keys" > "Create Key").
- Dépendances :
  ```
  pip install streamlit requests
  ```
- Exécutez localement avec `streamlit run chatbot_app.py` ou sur Streamlit Cloud.

**Durée :** 30-45 min.

---

## Étape 1 : Comprendre les Composants

### Explication
- **Streamlit** : Crée une interface chat avec `st.chat_message` et `st.chat_input`.
- **OpenRouter API** : Fournit un accès à des LLM open source via `/chat/completions` (format OpenAI).
- **DeepSeek Chat** : Modèle gratuit, rapide, idéal pour tests.
- **Flux** : Input utilisateur → Envoi à OpenRouter → Réponse du LLM → Affichage.

### Tâche
Obtenez votre clé API OpenRouter (commence par `sk-or-...`).

### Code
```python
# Pas de code ici, juste préparation
# Inscrivez-vous sur OpenRouter.ai et notez votre clé API
```

---

## Étape 2 : Interface de Base avec Streamlit

### Explication
- Créez une fenêtre Streamlit avec un historique de chat.
- Utilisez `st.session_state` pour stocker les messages.
- Affichez un champ de saisie et simulez une réponse pour tester.

### Code
```python
import streamlit as st

# Configurer la page (comme un Canvas)
st.set_page_config(page_title="Chatbot OpenRouter", page_icon="🤖", layout="wide")

# Titre
st.title("🤖 Chatbot avec DeepSeek (Open Source)")

# Initialiser l'historique
if "messages" not in st.session_state:
    st.session_state.messages = []

# Afficher les messages (comme un panneau de chat)
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])  # Affiche user/assistant

# Champ d'input utilisateur
if prompt := st.chat_input("Tapez votre message..."):
    # Ajouter message utilisateur
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.markdown(prompt)
    
    # Placeholder pour réponse IA
    with st.chat_message("assistant"):
        placeholder = st.empty()
        placeholder.markdown("Réponse en cours...")
        response = f"Réponse simulée à : {prompt}"  # Simulation
        placeholder.markdown(response)
        st.session_state.messages.append({"role": "assistant", "content": response})
```

### Tâche
Exécutez avec `streamlit run chatbot_app.py`. Tapez un message, vérifiez l'affichage.

---

## Étape 3 : Configurer l'API OpenRouter

### Explication
- Utilisez `requests` pour appeler l'API OpenRouter.
- Configurez headers (clé API) et payload (modèle, messages).
- Gérez les erreurs pour robustesse.

### Code
```python
import requests
import os

# Clé API (remplacez ou utilisez une variable d'environnement)
API_KEY = "YOUR_OPENROUTER_API_KEY"  # Ou os.getenv("OPENROUTER_API_KEY")

def get_llm_response(messages):
    """Appelle l'API OpenRouter pour obtenir une réponse du LLM."""
    url = "https://openrouter.ai/api/v1/chat/completions"
    headers = {
        "Authorization": f"Bearer {API_KEY}",  # Authentification
        "Content-Type": "application/json",
        "HTTP-Referer": "http://localhost:8501",  # URL de l'app
        "X-Title": "Chatbot Streamlit"  # Nom de l'app
    }
    data = {
        "model": "deepseek/deepseek-chat:free",  # Modèle gratuit
        "messages": messages,  # Historique
        "max_tokens": 500,  # Limite réponse
        "temperature": 0.7  # Créativité
    }
    try:
        response = requests.post(url, headers=headers, json=data)
        response.raise_for_status()  # Vérifie erreurs HTTP
        return response.json()["choices"][0]["message"]["content"]
    except requests.exceptions.RequestException as e:
        return f"Erreur API : {e}"
    except KeyError:
        return "Erreur dans la réponse du serveur."
```

### Tâche
Ajoutez votre clé API et testez la fonction dans un script séparé avec :
```python
print(get_llm_response([{"role": "user", "content": "Salut !"}]))
```

---

## Étape 4 : Intégrer l'API dans le Chat

### Explication
- Remplacez la réponse simulée par un appel API.
- Passez tout l'historique pour un contexte conversationnel.
- Mettez à jour le placeholder dynamiquement.

### Code
Remplacez la partie après `if prompt := st.chat_input(...)` par :

```python
if prompt := st.chat_input("Tapez votre message..."):
    # Ajouter message utilisateur
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.markdown(prompt)
    
    # Appeler l'API
    with st.chat_message("assistant"):
        placeholder = st.empty()
        placeholder.markdown("Réponse en cours...")
        
        # Préparer l'historique pour l'API
        api_messages = [{"role": msg["role"], "content": msg["content"]} 
                       for msg in st.session_state.messages]
        
        # Obtenir réponse
        llm_response = get_llm_response(api_messages)
        placeholder.markdown(llm_response)
        
        # Ajouter à l'historique
        st.session_state.messages.append({"role": "assistant", "content": llm_response})
```

### Tâche
Relancez l'app. Testez avec : "Explique-moi l'IA en 3 phrases." Vérifiez la réponse.

---

## Étape 5 : Ajouter un Prompt Système

### Explication
- Un message système initial guide le comportement du LLM (ex. : ton amical).
- Ajoutez-le à l'initialisation de l'historique.

### Code
Modifiez l'initialisation :

```python
if "messages" not in st.session_state:
    st.session_state.messages = [
        {"role": "system", "content": "Tu es un assistant IA amical et concis."}
    ]
```

### Tâche
Testez avec des questions variées. Notez si le ton change.

---

## Étape 6 : Code Complet

### Explication
Voici l'app complète, sans streaming pour simplicité. Copiez dans `chatbot_app.py`.

### Code
```python
import streamlit as st
import requests
import os

# Configurer Streamlit
st.set_page_config(page_title="Chatbot OpenRouter", page_icon="🤖", layout="wide")
st.title("🤖 Chatbot avec DeepSeek (Open Source)")

# Clé API
API_KEY = "YOUR_OPENROUTER_API_KEY"

def get_llm_response(messages):
    """Appelle l'API OpenRouter."""
    url = "https://openrouter.ai/api/v1/chat/completions"
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
        "HTTP-Referer": "http://localhost:8501",
        "X-Title": "Chatbot Streamlit"
    }
    data = {
        "model": "deepseek/deepseek-chat:free",
        "messages": messages,
        "max_tokens": 500,
        "temperature": 0.7
    }
    try:
        response = requests.post(url, headers=headers, json=data)
        response.raise_for_status()
        return response.json()["choices"][0]["message"]["content"]
    except requests.exceptions.RequestException as e:
        return f"Erreur API : {e}"
    except KeyError:
        return "Erreur dans la réponse."

# Initialiser l'historique avec prompt système
if "messages" not in st.session_state:
    st.session_state.messages = [
        {"role": "system", "content": "Tu es un assistant IA amical et concis."}
    ]

# Afficher les messages
for message in st.session_state.messages:
    with st.chat_message(message["role"]):
        st.markdown(message["content"])

# Input utilisateur
if prompt := st.chat_input("Tapez votre message..."):
    st.session_state.messages.append({"role": "user", "content": prompt})
    with st.chat_message("user"):
        st.markdown(prompt)
    
    with st.chat_message("assistant"):
        placeholder = st.empty()
        placeholder.markdown("Réponse en cours...")
        api_messages = [{"role": msg["role"], "content": msg["content"]} 
                       for msg in st.session_state.messages]
        llm_response = get_llm_response(api_messages)
        placeholder.markdown(llm_response)
        st.session_state.messages.append({"role": "assistant", "content": llm_response})
```

### Tâche
Exécutez et testez une conversation multi-tours (ex. : "Qu'est-ce que Python ?" puis "Et Java ?").

---

## Étape 7 : Déploiement sur Streamlit Cloud

### Explication
- Partagez l'app en ligne via Streamlit Cloud (gratuit).
- Créez un repo GitHub avec `chatbot_app.py` et `requirements.txt`.

### Code pour requirements.txt
```
streamlit
requests
```

### Instructions
1. Créez un repo GitHub, poussez `chatbot_app.py` et `requirements.txt`.
2. Connectez-vous à [share.streamlit.io](https://share.streamlit.io).
3. Sélectionnez le repo, configurez la clé API comme secret (Settings > Secrets).
4. Déployez !

### Tâche
Déployez et partagez le lien.

---

## Étape 8 : Bonus – Streaming de Réponse (Optionnel)

### Explication
- Ajoutez le streaming pour voir la réponse s'écrire token par token.
- Nécessite `import json` et une nouvelle fonction.

### Code
Ajoutez `import json` en haut, et remplacez `get_llm_response` par :

```python
def get_llm_response_stream(messages):
    """Appelle l'API OpenRouter en mode streaming."""
    url = "https://openrouter.ai/api/v1/chat/completions"
    headers = {
        "Authorization": f"Bearer {API_KEY}",
        "Content-Type": "application/json",
        "HTTP-Referer": "http://localhost:8501",
        "X-Title": "Chatbot Streamlit"
    }
    data = {
        "model": "deepseek/deepseek-chat:free",
        "messages": messages,
        "max_tokens": 500,
        "temperature": 0.7,
        "stream": True
    }
    full_response = ""
    try:
        response = requests.post(url, headers=headers, json=data, stream=True)
        response.raise_for_status()
        for line in response.iter_lines():
            if line:
                line = line.decode('utf-8')
                if line.startswith('data: '):
                    data = line[6:]
                    if data == '[DONE]':
                        break
                    json_data = json.loads(data)
                    token = json_data["choices"][0]["delta"].get("content", "")
                    full_response += token
                    st.session_state.current_response = full_response  # Stockage temporaire
                    placeholder.markdown(full_response + "▌")
        return full_response
    except Exception as e:
        return f"Erreur : {e}"
```

Modifiez l'appel dans l'input :
```python
llm_response = get_llm_response_stream(api_messages)
st.session_state.messages.append({"role": "assistant", "content": st.session_state.current_response})
```

### Tâche
Testez le streaming. Comparez avec la version non-streamée.

---

## Exécution dans Colab (Alternative)

### Explication
Colab n'a pas d'interface graphique native, mais vous pouvez utiliser `ngrok` pour Streamlit.

### Code pour Colab
```python
!pip install streamlit pyngrok
from pyngrok import ngrok

# Écrire le code dans un fichier
with open("chatbot_app.py", "w") as f:
    f.write('''[INSÉREZ LE CODE COMPLET CI-DESSUS]''')

# Lancer ngrok et Streamlit
!ngrok authtoken YOUR_NGROK_TOKEN  # Obtenez votre token sur ngrok.com
public_url = ngrok.connect(8501)
print(f"Accédez à l'app : {public_url}")
!streamlit run chatbot_app.py &
```

### Tâche
Obtenez un token ngrok, exécutez dans Colab, ouvrez l'URL fournie.

---

## Conclusion

Vous avez créé un chatbot Streamlit avec un LLM open source via OpenRouter ! Ce tutoriel est optimisé pour un affichage Canvas-like (explications suivies de code). Il est simple, robuste, et prêt à l'emploi. Pour approfondir, ajoutez des options comme un selectbox pour modèles ou un historique téléchargeable. Consultez la [doc OpenRouter](https://openrouter.ai/docs) et [Streamlit](https://docs.streamlit.io/). Bonne continuation ! 🚀