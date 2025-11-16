# PortfolioHUB-Final
# 🚀 PortfolioHUB - Implementação Final

[cite_start]Este é o repositório principal do PortfolioHUB, implementado seguindo o desafio do Bootcamp I CEUB 2025[cite: 1, 6]. [cite_start]O projeto foca em boas práticas de Git/GitHub, Segurança e o uso do Google GEMINI como guia[cite: 15, 39].

## 1. Estrutura e Integração (Seção 2)
* **Tecnologia:** HTML, CSS e JavaScript puros (site estático).
* **Hospedagem:** GitHub Pages, implantado a partir do branch `main` e pasta `/ (root)`.
* [cite_start]**Integração de Projetos:** O projeto `Bootcamp` é anexado utilizando um **Submódulo Git** (`./projetos/bootcamp`), demonstrando a integração de repositórios externos[cite: 33].

## 2. Gestão de Usuários e Segurança (Seção 3)
[cite_start]Para garantir a robustez e a segurança do código[cite: 55], implementamos uma política de controle de acesso rígida:

### Política de Proteção de Branch
O branch principal (`main`) é **protegido**. [cite_start]Ninguém pode enviar código diretamente (`git push origin main`)[cite: 36].

* **Requisito:** É obrigatório criar um Pull Request (PR) para qualquer alteração.
* **Aprovação:** O PR exige **pelo menos 1** aprovação de revisor antes que o código possa ser mesclado.

## 3. Fluxo de Colaboração (Seção 4)
[cite_start]Para colaborar e garantir o controle de acesso e versão[cite: 40], siga este protocolo:

1.  **Crie um Branch de Feature:** `git checkout -b feature/sua-funcionalidade`
2.  **Faça o Commit:** Adicione e confirme suas alterações.
3.  **Envie:** `git push origin feature/sua-funcionalidade`
4.  **Crie o Pull Request (PR):** No GitHub, abra um PR para mesclar **`feature/sua-funcionalidade`** em **`main`**.
5.  **Aguarde a Revisão:** O código será revisado antes de ser publicado.

---

Agora que você tem o conteúdo exato, prossiga com os passos **4.1 a 4.3** do bloco de comandos para enviar tudo para o novo repositório `PortfolioHUB-Final`.