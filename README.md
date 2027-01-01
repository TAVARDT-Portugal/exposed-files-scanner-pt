<p align="center">
  <a href="https://ag.tavardt.com/pt/">
    <img src="https://ag.tavardt.com/assets/img/tavardt-banner.png" alt="TAVARDT" width="1024" />
  </a>
</p>

# Auditor de Ficheiros Expostos & RGPD Art. 33.º & CNPD

[![CI](https://github.com/TAVARDT-Portugal/verificador-ficheiros-expostos-cnpd/actions/workflows/ci.yml/badge.svg)](https://github.com/TAVARDT-Portugal/verificador-ficheiros-expostos-cnpd/actions/workflows/ci.yml)
[![TAVARDT Diagnóstico Web](https://img.shields.io/badge/TAVARDT-Diagn%C3%B3stico%20Web-1e00ff.svg)](https://tools.tavardt.com/pt/verificador-ficheiros-expostos/)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

RGPD Art. 33.º (notificação de violações de dados à CNPD em 72 horas) e Lei n.º 58/2019 para prevenção de fugas em Portugal.

***

## 1. Rotas Críticas & Validação Anti-Falso-Positivo

Ao contrário de scanners simples que apenas verificam HTTP 200, este auditor valida assinaturas de conteúdo (`.env`, `.git/HEAD`, `.sql`, `.json`, `.aws/credentials`) e descarta páginas HTML de soft-404.

***

## 2. Utilização Rápida (CLI Sem Dependências)

```bash
python scanner.py https://o-seu-site.pt
python scanner.py https://o-seu-site.pt --markdown --strict
```

```text
============================================================================
  TAVARDT: Verificador de Ficheiros Expostos & RGPD Art. 33.º & CNPD
============================================================================
  Alvo: https://o-seu-site.pt
  Pontuação:  [####################] 100/100 (Nota A+)
  Estado: SEGURO (>= 80)
============================================================================
```

***

## 3. Automação no GitHub Actions (CI/CD)

```yaml
name: Exposed Files Audit
on: [push, pull_request]

jobs:
  exposed-files:
    runs-on: ubuntu-latest
    steps:
      - uses: TAVARDT-Portugal/verificador-ficheiros-expostos-cnpd@v1
        with:
          target: https://o-seu-site.pt
          strict: "true"
          format: "markdown"
```

***

## 4. Testes Automatizados

```bash
python -m unittest discover -s tests -p "test_*.py" -v
```

***

## 5. Perguntas Frequentes (FAQ Legal & Técnico)

### 1. Como este verificador previne violações notificáveis à CNPD (RGPD Art. 33.º)?

O Art. 33.º do RGPD obriga a notificar a CNPD no prazo de 72 horas após conhecimento de uma violação. Detetar `.env`, `.git` ou dumps `.sql` públicos antes de ir para produção evita fugas críticas.

### 2. Como evita falsos positivos em sites que devolvem HTTP 200 em páginas 404?

Valida assinaturas reais de conteúdo e descarta páginas HTML de soft-404.

### 3. O que fazer quando um ficheiro `.env` ou `.aws/credentials` é encontrado?

Remova o acesso público de imediato, bloqueie ficheiros ocultos no servidor/WAF e faça rotação de todas as chaves expostas.

### 4. Posso bloquear deploys no GitHub Actions?

Sim, definindo `strict: "true"` na Action para falhar o workflow perante qualquer exposição.

### 5. A ferramenta é segura para ambientes de produção?

Sim, executa apenas 12 pedidos HTTP GET de leitura em rotas padrão.

***

## Ligações Úteis

* **Verificador Web Gratuito:** https://tools.tavardt.com/pt/verificador-ficheiros-expostos/
* **Portal Corporativo:** https://ag.tavardt.com/pt/
* **Contacto Técnico:** https://ag.tavardt.com/pt/contacto/

***

## Licença

Distribuído sob a Licença MIT. Consulte [LICENSE](LICENSE).

© 2027 TAVARDT. Todos os direitos reservados.
