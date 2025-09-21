# Implementação no Alice

## Classes e Objetos
- **Personagem (superclasse)**  
  *Atributos:* nome, idioma, emoção, temDispositivo  
  *Métodos:* falar(), ouvir(), reagirFalha()  

- **Subclasses de Personagem**  
  - **Criança** → reage desenhando/gesticulando  
  - **Idosa** → reage falando devagar  
  - **Comerciante** → reage usando cartazes com ícones  
  - **Prefeita** → reage criando regras e organizando  

- **DispositivoTradutor**  
  *Atributos:* status, idiomaPadrao  
  *Método:* traduzir(msg, de, para)  

- **Cidade**  
  *Métodos:* cairBugGlobal(), restaurarServicos()  

---

## Conceitos de Orientação a Objetos (OO)

- **Abstração:**  
  O método `traduzir()` representa de forma simples o funcionamento do tradutor automático.  
- **Encapsulamento:**  
  Emoção e idioma são atributos privados, acessados apenas por métodos.  
- **Herança:**  
  `Personagem` é a superclasse; Criança, Idosa, Comerciante e Prefeita são subclasses.  
- **Polimorfismo:**  
  O método `reagirFalha()` é implementado de forma diferente em cada subclasse.  
- **Persistência de Estado:**  
  Quando o bug acontece, o `statusTradutor` permanece alterado (FALHANDO) até a resolução no final.  

---

## Eventos no Alice

- **Quando o mundo começa:**  
  `iniciarCena(1)`  

- **Gatilho de Bug:**  
  `statusTradutor = "FALHANDO"`  

- **Override do método reagirFalha():**  
  - Criança → gesto/desenho  
  - Idosa → fala lentamente  
  - Comerciante → usa cartazes  
  - Prefeita → apresenta regras  

---

## Duração
Cenas rápidas de 20 a 35 segundos → total de **3 a 5 minutos** de animação.

---

# UML & Diagramas

## Diagrama de Classes (texto)

        +------------------+
        |    Personagem    |
        |------------------|
        | nome             |
        | idioma           |
        | emocao           |
        | temDispositivo   |
        |------------------|
        | falar()          |
        | ouvir()          |
        | reagirFalha()    |
        +------------------+
              / |  |  \
             /  |  |   \
            /   |  |    \
           v    v  v     v
   +---------+ +-------+ +-----------+ +---------+
   | Criança | | Idosa | | Comercian.| | Prefeita|
   +---------+ +-------+ +-----------+ +---------+
<html><head></head><body>
DispositivoTradutor
--
status
idiomaPadrao
----------------------
traduzir()
+----------------------+

</body></html>

<html><head></head><body>
Cidade
--
cairBug()
restaurar()
+-----------+

</body></html>


### Explicação
- **Herança:** Personagem → subclasses.  
- **Polimorfismo:** `reagirFalha()` diferente para cada personagem.  
- **Encapsulamento:** atributos como emoção são privados, acessados via métodos.  
- **Abstração:** `traduzir()` é uma versão simplificada da tradução.  
- **Persistência de Estado:** `statusTradutor` continua em falha até o final.

---

## Diagrama de Sequência (Cena 3)


### Explicação
- **Herança:** Personagem → subclasses.  
- **Polimorfismo:** `reagirFalha()` diferente para cada personagem.  
- **Encapsulamento:** atributos como emoção são privados, acessados via métodos.  
- **Abstração:** `traduzir()` é uma versão simplificada da tradução.  
- **Persistência de Estado:** `statusTradutor` continua em falha até o final.

---

## Diagrama de Sequência (Cena 3)

Criança -> DispositivoTradutor : traduzir("Olá")
DispositivoTradutor -> Criança : erro("???")
Criança -> Idosa : gesto(desenho)
Idosa -> Criança : confirmar(gesto)


### Explicação
Mostra o fluxo quando o tradutor falha e os personagens encontram outra forma de comunicação.  
Exemplo de **polimorfismo**: cada personagem reage de forma diferente ao mesmo problema.

### Explicação
Mostra o fluxo quando o tradutor falha e os personagens encontram outra forma de comunicação.  
Exemplo de **polimorfismo**: cada personagem reage de forma diferente ao mesmo problema.
