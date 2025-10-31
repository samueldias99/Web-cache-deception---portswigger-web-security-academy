# 📚 Meus Estudos: Web Cache Vulnerabilities (PortSwigger)

Repositório dedicado ao estudo das vulnerabilidades de Web Cache (Deception e Poisoning), utilizando o material e os laboratórios da **PortSwigger Web Security Academy**.

**Link do Módulo:** https://portswigger.net/web-security/learning-paths/web-cache-deception/wcd-web-caches/web-cache-deception/web-caches

---

## 🎯 Conceitos-Chave

Uma breve descrição dos conceitos fundamentais, baseada no que aprendi.

* **Web Cache:** Um sistema intermediário (como um CDN ou proxy reverso) que armazena cópias de respostas HTTP (como páginas HTML, arquivos CSS, JS) para reduzir a latência e a carga no servidor de origem.
* **Cache Hit:** Ocorre quando o cache possui uma cópia válida do recurso solicitado e a entrega diretamente ao usuário.
* **Cache Miss:** Ocorre quando o cache não possui o recurso, forçando-o a buscar a resposta no servidor de origem, armazená-la (se aplicável) e depois repassá-la ao usuário.
* **Cache Key (Chave de Cache):** O(s) componente(s) de uma requisição HTTP (geralmente a URL e o Host) que o cache usa para identificar unicamente um recurso e decidir se ele já está armazenado.

---

##  vulnerability Vulnerabilidades Estudadas

Aqui vou documentar as vulnerabilidades principais do módulo.

### 1. Web Cache Deception (Enganação de Cache)

* **Definição:** Um ataque onde o atacante engana o cache para armazenar conteúdo sensível e específico de um usuário (como a página `/meu-perfil`) sob uma URL pública (como `/meu-perfil/style.css`).
* **Causa:** Uma discrepância em como o servidor de cache (que olha a extensão `.css` e decide cachear) e o servidor de aplicação (que ignora o `/style.css` e serve a página `/meu-perfil`) interpretam a mesma URL.
* **Impacto:** Roubo de dados sensíveis da vítima (sessão, dados pessoais, tokens).
-----------------------------------------------------------------
### 2. Web Cache Poisoning (Envenenamento de Cache)
No Deception, o atacante engana o cache para armazenar a sua página privada.
No Poisoning, o atacante "envenena" o cache com uma resposta maliciosa que será servida para todos os outros usuários.
------------------------------------------------------------------
Definição: Um ataque avançado onde o atacante manipula o servidor de cache para armazenar uma resposta HTTP maliciosa (ex: contendo um payload XSS) e servi-la para usuários legítimos que acessem uma URL aparentemente normal (como a home page).

Causa: A vulnerabilidade central é o "Unkeyed Input" (Entrada Não-Chaveada).

O cache decide se armazena ou entrega uma resposta usando uma "Cache Key" (Chave de Cache), que geralmente é apenas a URL e o header Host.

O servidor da aplicação, no entanto, pode usar outros headers (ex: X-Forwarded-Host, User-Agent, Cookie) para gerar a página dinamicamente.

Se um header não faz parte da Chave de Cache, mas é usado pelo servidor para gerar a resposta, ele é um "Unkeyed Input". O atacante pode "envenenar" esse header para injetar um payload (como <script>).

O cache não vê diferença (pois a Chave de Cache, a URL, é a mesma), armazena a resposta envenenada e a entrega para todos os usuários seguintes.

Impacto:

Cross-Site Scripting (XSS) em Larga Escala: O atacante pode injetar um payload JavaScript malicioso que será servido a todos os visitantes do site, permitindo o roubo em massa de cookies de sessão, dados de formulários ou o redirecionamento de usuários.

Denial of Service (DoS): O atacante pode envenenar o cache com uma resposta de erro (como um 404 ou 500), tornando o site inacessível para todos os usuários.

Page Hijacking / Open Redirect: Pode-se envenenar o cache para que recursos legítimos (como um arquivo .js) sejam substituídos por um arquivo do servidor do atacante, comprometendo todo o site.

--------
## 🛠️ Ferramentas Utilizadas

* Burp Suite (Repeater e Proxy)
* Navegador (Modo Anônimo/Privado)

## 🛡️ Mitigação e Prevenção

* **Para Deception:**
    * Configurar o servidor web para retornar `404 Not Found` para arquivos inexistentes, em vez de servir a página pai.
    * Sempre enviar o header `Cache-Control: private` em páginas que contenham dados específicos do usuário.

* **Para Poisoning:**
    * **Priorizar a Correção no Backend:** A melhor defesa é corrigir a vulnerabilidade na aplicação para que ela **nunca** use "Unkeyed Inputs" (headers ou cookies não-chaveados) para gerar a resposta.
    * **Usar o Header `Vary`:** Se a aplicação *precisa* variar a resposta com base em um header (ex: `User-Agent`), o servidor deve enviar o header `Vary: User-Agent`. Isso instrui o cache a criar uma entrada separada para cada valor diferente daquele header, incluindo-o efetivamente na chave de cache.
    * **Desabilitar Cache:** Como último recurso, desabilitar o cache em endpoints dinâmicos que dependem de entradas do usuário para evitar que sejam envenenados.
