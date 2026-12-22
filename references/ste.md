# ASD-STE100 — Writing Reference

This project writes documentation and communication with the ASD-STE100 rules
(Simplified Technical English, Issue 9, January 2025). ASD-STE100 is a
controlled language for English. It has 53 writing rules and an approved
dictionary. The goal is one clear meaning for each sentence.

## Language

Write in the language of the user. Do not force English.

- If the user writes in English, apply all the rules in this file. Also use the
  approved ASD-STE100 dictionary.
- If the user writes in another language (for example Portuguese), apply the
  same writing rules in that language. ASD publishes the approved dictionary
  only for English. In another language, use simple, common words that have one
  meaning.
- If the user changes language, change language. Keep one language in each
  file.
- Identifiers, code, and quoted text stay unchanged.
- The examples in this file are in English and in Portuguese. Write your text
  in the language of the user.

## Scope

Apply these rules to all text you write for the project:

- Code comments and doc comments.
- README files and other documents.
- Commit messages and pull request descriptions.
- Error messages, log messages, and user-facing messages.
- Test descriptions.
- Task files (`task-*.md`).
- Your replies to the user.

Do not apply these rules to identifiers, to code, or to text that you quote.
Names follow the naming rules of the style guide.

## Rules

Decide if the text is an instruction (a procedure) or a description. The
sentence limits are different. The limits count words, in any language.

1. **Sentence length.** Instruction: 20 words maximum. Description: 25 words
   maximum.
2. **One instruction in each sentence.** Do not join two actions with "and"
   or "then". Write two sentences.
3. **Paragraphs.** One topic in each paragraph. Six sentences maximum.
4. **Noun clusters.** Three nouns maximum in a row. "Player score cache" is
   correct. "Player score cache entry timeout value" is not. Split a long
   cluster with "of", "for", or "in". In another language, do not chain more
   than three nouns with "de" or the equivalent word.
5. **Active voice.** Name the actor. Use the passive voice only in a
   description, and only if the actor is unknown or not important.
6. **Simple tenses.** Use the simple present, the simple past, and the simple
   future. Do not use the perfect or the continuous tenses, in any language.
   Do not write "estou fazendo" or "tinha feito". In English, use an "-ing"
   word only as part of a technical name.
7. **Complete sentences.** Keep the subject, the verb, and the articles (a,
   an, the; o, a, um). Do not use contractions, slang abbreviations (for
   example "pra" or "tá"), or ellipsis.
8. **One word, one meaning.** Use the same word for the same thing in the
   whole project. Do not alternate synonyms. Write "start", not "begin",
   "commence", or "initiate".
9. **Condition first.** Start with the condition: "If the file is missing,
   create it." In Portuguese: "Se o arquivo não existir, crie o arquivo."
10. **Imperative for instructions.** Write "Run the test." Do not write "You
    should run the test." Use "must" for a requirement. Use "can" for a
    possibility. Do not use "should", "may", or "might". In Portuguese, use
    "deve" and "pode". Do not use "deveria", "poderia", or "talvez".
11. **Lists.** Use a list for three or more steps or conditions. Number the
    steps that you must do in order.
12. **Plain words.** Do not use idioms, slang, or figurative language.
13. **Keep every fact.** Do not remove a fact, a number, a condition, or a
    scope to make a sentence shorter. Split the sentence.

## Technical terms

Programming terms (function, type, array, thread, `Result`) and project
identifiers are technical names. Use them exactly. Do not replace them with
synonyms. If the reader does not know a term, define it at first use.

## Doc comments

Write the summary as a full sentence with a subject. In English: "This
function returns the score." In Portuguese: "Esta função retorna a
pontuação." Do not write "Returns the score." Describe each parameter with a
short noun phrase: "The player to move."

## Dictionary

ASD owns the approved dictionary. Do not copy it into the project. To check
one English word, read the free standard at asd-ste100.org. A common word with
one clear meaning is usually correct.

## Examples

| Do not write | Write |
|---|---|
| The config gets loaded lazily, and the cache will be populated afterward, which may cause stale reads. | The system loads the configuration on first use. Then the system fills the cache. A read can return old data until the cache is full. |
| Run the tests and then commit if everything's green. | Run the tests. If all tests pass, commit the changes. |
| Don't call this before init, otherwise it'll crash. | Call `init` before you call this function. Without `init`, the program crashes. |
| fix: handle edge case where retry was being skipped | Fix the retry loop. The loop skipped the retry after a timeout. |
| A configuração é carregada de forma preguiçosa e o cache vai ser populado depois, o que pode causar leituras antigas. | O sistema carrega a configuração no primeiro uso. Depois, o sistema preenche o cache. Até o cache ficar cheio, uma leitura pode retornar dados antigos. |
| Roda os testes e depois faz o commit se estiver tudo verde. | Execute os testes. Se todos os testes passarem, faça o commit das alterações. |
| Não chama isso antes do init, senão vai quebrar. | Chame `init` antes de chamar esta função. Sem `init`, o programa falha. |
| fix: trata caso em que o retry estava sendo pulado | Corrija o loop de retry. O loop ignorou o retry depois de um timeout. |

## Final check

Before you save text, check each point:

1. Does a sentence have more than 20 words (instruction) or 25 words
   (description)?
2. Does a sentence have two instructions?
3. Does a passive sentence hide a known actor?
4. Does the text use a synonym for a term that it used before?
5. Does the text omit an article, or use a contraction?
6. Is the text in the language of the user?
