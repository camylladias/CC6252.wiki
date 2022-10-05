prog -> ’programa’ declara bloco ’fimprog’. <br>
declara -> (inteiro | decimal|booleano) Id (, Id)*. <br>
bloco ->  (cmd)+ <br>
cmd -> cmdLeitura | cmdEscrita | cmdExpr | cmdSe | cmdFor | cmdWhile <br>
cmdLeitura -> leia ’(’ Id ’)’. <br>
cmdEscrita -> escreva ’(’ Texto | Id ’)’. <br>
cmdSe ->  se ’(’ expr op_rel expr ’)’ ’{’ cmd+ ’}’ (senao ’{’ cmd+ ’}’)? <br>
cmdExpr -> Id ’:’ ’=’ expr. <br>
cmdFor -> para ’(’ cmdExpr ‘,’  cp_rel NUM‘,’cmdExpr  ’)’ (parafinal ’{’ cmd+ ’}’) <br>
cp_rel -> ’<’ | ’>’ | ’<’ ’=’ | ’>’ ’=’ | ’!’ ’=’ | ’=’ ’=’ <br>
expr -> expr ’+’ termo | expr ’-’ termo | termo <br>
termo -> termo ’*’ fator | termo ’/’ fator | fator <br>
fator -> NUM | ID | ’(’ expr ’)’ <br>
texto -> ’ "’ (0-9 | a-z | A-Z | ’ ’ )+ ’ "’ <br>
NUM -> ([0-9])+ <br>
ID -> ([a-z] | [A-Z])([a-z] | [A-Z] | [0-9])* <br>
booleano -> True|False <br>


para (int i=0,i<=10|id,i=i+2)
enquanto (true)
