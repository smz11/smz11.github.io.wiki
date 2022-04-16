### Возможности
- Вытянуть процесс
- Вытянуть куб
- Вытянуть измерение

### Параметры
- pSubj
- pPathFrom
- pPathTo
- pMode

### Листинг (Linux)
```
DatasourceType = 'NULL' ; 
vsTempName = 'zTemp_BLOCKMEMBERSHIP' ;

# 1- подготовили админ часть - добавили атрибуты в нужные нам измерения. и обнулили их если они раньше существовали "admin"
# 2- анализ процесса с выявлением входящих кубов, измерений и процессов (на всю глубину вложенности). "generate"
# 2-измерения
# 2-кубы
# 2- генерация списка "list"
# 3-копирование всех нужных файлов во временную папку. "copy"
# 4-осталось проанализировать rux... и добавить атрибут кубам "есть рух"


# админ режим - создание необходимых атрибутов; 
IF ( pMode @= 'admin' ) ; 

vsDimName1 = '}Dimensions' ; 
vsDimName2 = '}Cubes' ; 
vsDimName3 = '}Processes' ; 

vsDimName1a = '}ElementAttributes_}Dimensions' ; 
vsDimName2a = '}ElementAttributes_}Cubes' ; 
vsDimName3a = '}ElementAttributes_}Processes' ; 

IF ( DimensionElementExists ( vsDimName1 , vsDimName1a ) = 0 ) ; 
  #Если у этого измерения раньше не было ни одного атрибута - сразу его добавляем
  ATTRINSERT ( vsDimName1, '' , vsTempName, 'N' );
ELSE; 
  #а если был хоть один атрибут...
  IF ( DimensionElementExists ( vsDimName1a , vsTempName ) = 1 ) ; 
  #добавляем с предварительной очисткой
    ATTRDELETE ( vsDimName1 , vsTempName ) ; 
    ATTRINSERT ( vsDimName1 , '' , vsTempName , 'N' ) ; 
  ELSE ;
  # или просто добавляем..
    ATTRINSERT ( vsDimName1 , '' , vsTempName , 'N' ) ; 
  ENDIF ; 
ENDIF ; 

IF ( DimensionElementExists ( vsDimName1 , vsDimName2a ) = 0 ) ; 
  #Если у этого измерения раньше не было ни одного атрибута - сразу его добавляем
  ATTRINSERT ( vsDimName2, '' , vsTempName, 'N' );
ELSE; 
  #а если был хоть один атрибут...
  IF ( DimensionElementExists ( vsDimName2a , vsTempName ) = 1 ) ; 
  #добавляем с предварительной очисткой
    ATTRDELETE ( vsDimName2 , vsTempName ) ; 
    ATTRINSERT ( vsDimName2 , '' , vsTempName , 'N' ) ; 
  ELSE ;
  # или просто добавляем..
    ATTRINSERT ( vsDimName2 , '' , vsTempName , 'N' ) ; 
  ENDIF ; 
ENDIF ; 

IF ( DimensionElementExists ( vsDimName1 , vsDimName3a ) = 0 ) ; 
  #Если у этого измерения раньше не было ни одного атрибута - сразу его добавляем
  ATTRINSERT ( vsDimName3, '' , vsTempName, 'N' );
ELSE; 
  #а если был хоть один атрибут...
  IF ( DimensionElementExists ( vsDimName3a , vsTempName ) = 1 ) ; 
  #добавляем с предварительной очисткой
    ATTRDELETE ( vsDimName3 , vsTempName ) ; 
    ATTRINSERT ( vsDimName3 , '' , vsTempName , 'N' ) ; 
  ELSE ;
  # или просто добавляем..
    ATTRINSERT ( vsDimName3 , '' , vsTempName , 'N' ) ; 
  ENDIF ; 
ENDIF ; 
ENDIF ; 


psubj = lower (psubj) ;


# анализ процесса с выявлением входящих кубов, измерений и процессов (на всю глубину вложенности) с генерацией списка. "generate"
IF ( pMode @= 'generate' ) ; 

pSubj = lower (pSubj) ;
DatasourceType = 'CHARACTERDELIMITED' ; 
DatasourceNameForServer = pPathFrom | pSubj | '.pro' ;
DatasourceNameForClient = pPathFrom | pSubj | '.pro' ;  

ENDIF ; 

# анализ правил с выявлением входящих кубов, измерений и процессов (на всю глубину вложенности) с генерацией списка. "generaterux"
IF ( pMode @= 'generaterux' ) ; 

pSubj = 'CF{06.01.Anali' ; 
pSubj = lower (pSubj) ;
DatasourceType = 'CHARACTERDELIMITED' ; 
DatasourceNameForServer = pPathFrom | pSubj | '.rux' ;
DatasourceNameForClient = pPathFrom | pSubj | '.rux' ;  

ENDIF ; 

# списочек ; 
IF ( pMode @= 'list' ) ; 

DatasourceASCIIDelimiter='. ';
DatasourceASCIIQuoteCharacter='';

TextOutput ( pTempDir | 'list.txt' , '========= Измерения =========') ; 
i = 1 ; 
count = 1 ; 
WHILE ( i <=DIMSIZ ( '}Dimensions' ) ) ; 
IF ( ATTRN ( '}Dimensions' , DIMNM ('}Dimensions', i) , vsTempName ) = 1 ) ; 
TextOutput ( pTempDir | 'list.txt' , numbertostring ( count ) , DIMNM ('}Dimensions', i ) ) ; 
count = count + 1 ; 
ENDIF ; 
i = i + 1 ; 
END ; 
TextOutput ( pTempDir | 'list.txt' , '========= Кубы =========') ; 
i = 1 ; 
count = 1 ; 
WHILE ( i <=DIMSIZ ( '}Cubes' ) ) ; 
IF ( ATTRN ( '}Cubes' , DIMNM ('}Cubes', i) , vsTempName ) = 1 ) ; 
TextOutput ( pTempDir | 'list.txt' , numbertostring ( count ) , DIMNM ('}Cubes', i ) ) ; 
count = count + 1 ; 
ENDIF ; 
i = i + 1 ; 
END ; 
TextOutput ( pTempDir | 'list.txt' , '========= Процессы =========') ; 
i = 1 ; 
count = 1 ; 
WHILE ( i <=DIMSIZ ( '}Processes' ) ) ; 
IF ( ATTRN ( '}Processes' , DIMNM ('}Processes', i) , vsTempName ) = 1 ) ; 
TextOutput ( pTempDir | 'list.txt' , numbertostring ( count ) , DIMNM ('}Processes', i ) ) ; 
count = count + 1 ; 
ENDIF ; 
i = i + 1 ; 
END ; 

ENDIF ; 

IF ( pMode @= 'try' ) ; 
textoutput ( pTempDir | '1.txt' , pPathFrom , pPathTo ); 
ExecuteCommand ( 'cp /data/tm1models/data/}elementattributes_measures{li{ratelp.dim /data/tm1models/temp/hlkz_block/' , 1 ) ; 

ENDIF ; 

# копирование ; 
IF ( pMode @= 'copy' ) ; 

i = 1 ; 
WHILE ( i <=DIMSIZ ( '}Dimensions' ) ) ; 
IF ( ATTRN ( '}Dimensions' , DIMNM ('}Dimensions', i) , vsTempName ) = 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | lower(DIMNM ('}Dimensions', i)) | '.dim ' | pPathTo , 1 ) ; 
ENDIF ; 
i = i + 1 ; 
END ; 

i = 1 ; 
WHILE ( i <=DIMSIZ ( '}Cubes' ) ) ; 
IF ( ATTRN ( '}Cubes' , DIMNM ('}Cubes', i) , vsTempName ) = 1 ) ; 
  # 1. Скопировать куб
    ExecuteCommand ( 'cp ' | pPathFrom | lower(DIMNM ('}Cubes', i)) | '.cub ' | pPathTo , 1 ) ; 
  # 2. Скопировать правила
    ExecuteCommand ( 'cp ' | pPathFrom | lower(DIMNM ('}Cubes', i)) | '.rux ' | pPathTo , 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | lower(DIMNM ('}Cubes', i)) | '.dr ' | pPathTo , 1 ) ; 
  # 3. Скопировать вьюхи 
#    ExecuteCommand ( 'cp ' | pPathFrom | lower(DIMNM ('}Cubes', i)) | '}vues ' | pPathTo | lower(DIMNM ('}Cubes', i)) | '}vues' , 1 ) ; 
ENDIF ; 
i = i + 1 ; 
END ; 

i = 1 ; 
WHILE ( i <=DIMSIZ ( '}Processes' ) ) ; 
IF ( ATTRN ( '}Processes' , DIMNM ('}Processes', i) , vsTempName ) = 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | lower(DIMNM ('}Processes', i)) | '.pro ' | pPathTo , 1 ) ; 
ENDIF ; 
i = i + 1 ; 
END ; 

ENDIF ; 




NumericGlobalVariable ( 'nrec' ) ; 

nrec = nrec + 1 ; 



# вытягиваем все процессы ; 

IF ( pMode @= '0' ) ; 

ExecuteCommand ( 'cp  /data/tm1models/data/' | pSubj | '.pro /data/tm1models/temp/hlkz_block/' , 1 ) ; 
DatasourceNameForServer = '/data/tm1models/data/' | pSubj | '.pro' ;
DatasourceNameForClient = '/data/tm1models/data/' | pSubj | '.pro' ;  

ENDIF ; 



# 2-й режим: Затянуть всё по измерению.
IF ( pMode @= '2' ) ;  
    vsDim = pSubj ; 
  # 1. Скопировать измерение
    ExecuteCommand ( 'cp ' | pPathFrom | vsDim | '.dim ' | pPathTo , 1 ) ; 
  # 2. Скопировать атрибуты измерения
    ExecuteCommand ( 'cp ' | pPathFrom | '}elementattributes_' | vsDim | '.cub ' | pPathTo , 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | '}elementattributes_' | vsDim | '.dim ' | pPathTo , 1 ) ; 
  # 3. Скопировать сабсеты 
#    ExecuteCommand ( 'cmd /c IF exist ' | pPathFrom | vsDim | '}subs ( md ' | pPathTo | vsDim | '}subs )' , 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | vsDim | '}subs ' | pPathTo | vsDim | '}subs' , 1 ) ; 
ENDIF ; 

# 3-й режим: Затянуть всё по кубу.
IF ( pMode @= '3' ) ; 
    vsCube = pSubj ; 
  # 1. Скопировать куб
    ExecuteCommand ( 'cp ' | pPathFrom | vsCube | '.cub ' | pPathTo , 1 ) ; 
  # 2. Скопировать правила
    ExecuteCommand ( 'cp ' | pPathFrom | vsCube | '.rux ' | pPathTo , 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | vsCube | '.dr ' | pPathTo , 1 ) ; 
  # 3. Скопировать вьюхи 
#    ExecuteCommand ( 'cmd /c IF exist ' | pPathFrom | vsCube | '}vues ( md ' | pPathTo |  vsCube | '}vues )' , 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | vsCube | '}vues ' | pPathTo | vsCube | '}vues' , 1 ) ; 
  # 4. Скопировать пиклисты
    ExecuteCommand ( 'cp ' | pPathFrom | '}picklist_' | vsCube | '.cub ' | pPathTo , 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | '}picklist_' | vsCube | '.rux ' | pPathTo , 1 ) ; 
    ExecuteCommand ( 'cp ' | pPathFrom | '}picklist_' | vsCube | '.dim ' | pPathTo , 1 ) ; 

#Затягиваем все измерения куба
d = 1 ; 
WHILE ( d<=30 ) ; 
vsDimm = TABDIM ( vsCube , d ) ; 
# TextOutput ( pPathTo | 'log.txt' , vsDimm ) ;
IF ( vsDimm @<> '' ) ; 
  ExecuteProcess ( 'Sys{ImportBlock' , 'pSubj' , vsDimm , 'pPathFrom' , pPathFrom , 'pPathTo' , pPathTo , 'pMode' , '2' ) ; 
ENDIF ; 
d = d + 1 ; 
END ; 

ENDIF ; 

# 4-й режим: скопировать процесс.
IF ( pMode @= '4' ) ; 
    vsProc = pSubj ; 
    ExecuteCommand ( 'cp ' | pPathFrom | vsProc | '.pro ' | pPathTo , 1 ) ; 
ENDIF ; 

# 5-й режим: скопировать правила пиклистов
IF ( pMode @= '5' ) ; 
    vsCube = pSubj ; 
    ExecuteCommand ( 'cp ' | pPathFrom | '}picklist_' | vsCube | '.rux ' | pPathTo , 1 ) ; 
ENDIF ; 
vRow = 1 ; 

#Section Metadata
#****Begin: Generated Statements***
#****End: Generated Statements****

vRow = vRow + 1 ; 

IF ( pMode @= 'generaterux' ) ; 
v1 = trim ( v1 ) ; 
# Пропуск закомментированных
IF ( SUBST ( v1 , 1 , 1 ) @= '#' ) ; 
  ItemSkip ; 
ENDIF ; 

vsOstatok = v1 ; 
WHILE ( vsOstatok @<> '' ) ; 
# Ищем первую DB( в листинге правила. Если есть, значит это куб затем ищем закрывающую кавычку и то что между ними - это искомое название. И т.д.
vnPointer = SCAN ( 'DB(' , vsOstatok ) ; 
IF ( vnPointer > 0 ) ; 
vsOstatok = SUBST ( vsOstatok , vnPointer + 4 , 9999 ) ; 
vnPointer = SCAN ( CHAR(39) , vsOstatok ) ; 
IF ( vnPointer > 0 ) ; 
# есть слово начало
vsStr = SUBST ( vsOstatok , 1 , vnPointer - 1 ) ; 
vsOstatok = SUBST ( vsOstatok , vnPointer + 1 , 9999 ) ; 

IF ( DimensionElementExists ( '}Cubes' , vsStr) = 1 ) ; 
  ATTRPUTN ( 1, '}Cubes', vsStr , vsTempName ) ; 
  IF ( DimensionElementExists ( '}Cubes' , '}picklist_' | vsStr ) = 1 ) ; 
    ATTRPUTN ( 1, '}Cubes', '}picklist_' | vsStr , vsTempName ) ; 
  ENDIF ; 
  #Затягиваем все измерения куба
  d = 1 ; 
  WHILE ( d<=30 ) ; 
  vsDimm = TABDIM ( vsStr , d ) ; 
  IF ( vsDimm @<> '' ) ; 
    ATTRPUTN ( 1, '}Dimensions', vsDimm , vsTempName ) ; 
    IF ( DimensionElementExists ( '}Dimensions' , '}elementattributes_' | vsDimm ) = 1 ) ; 
      ATTRPUTN ( 1, '}Dimensions', '}elementattributes_' | vsDimm , vsTempName ) ; 
      ATTRPUTN ( 1, '}Cubes', '}elementattributes_' | vsDimm , vsTempName ) ; 
    ENDIF ; 
  ENDIF ; 
  d = d + 1 ; 
  END ;  
ENDIF ; 
# есть слово конец
ELSE ; 
vsOstatok = '' ;
ENDIF ; 
ELSE ; 
vsOstatok = '' ;
ENDIF ; 
END ; 


ENDIF ; 

IF ( pMode @= 'generate' ) ; 
v1 = trim ( v1 ) ; 
# Пропуск закомментированных
IF ( SUBST ( v1 , 1 , 1 ) @= '#' ) ; 
  ItemSkip ; 
ENDIF ; 

vsOstatok = v1 ; 
WHILE ( vsOstatok @<> '' ) ; 
# Ищем первую одинарную кавычку ' - CHAR(39) в листинге процесса. Если она есть, затем ищем вторую и то что между ними - это искомое название. И т.д. по всем парам кавычек в строках
vnPointer = SCAN ( CHAR(39) , vsOstatok ) ; 
IF ( vnPointer > 0 ) ; 
vsOstatok = SUBST ( vsOstatok , vnPointer + 1 , 9999 ) ; 
vnPointer = SCAN ( CHAR(39) , vsOstatok ) ; 
IF ( vnPointer > 0 ) ; 
# есть слово начало
vsStr = SUBST ( vsOstatok , 1 , vnPointer - 1 ) ; 
vsOstatok = SUBST ( vsOstatok , vnPointer + 1 , 9999 ) ; 

# проставляем в временный атрибут пометку, если нашли процесс, измерение или куб
IF ( DimensionElementExists ( '}Dimensions' , vsStr ) = 1 ) ; 
  ATTRPUTN ( 1, '}Dimensions', vsStr , vsTempName ) ; 
  IF ( DimensionElementExists ( '}Dimensions' , '}elementattributes_' | vsStr ) = 1 ) ; 
    ATTRPUTN ( 1, '}Dimensions', '}elementattributes_' | vsStr , vsTempName ) ; 
    ATTRPUTN ( 1, '}Cubes', '}elementattributes_' | vsStr , vsTempName ) ; 
  ENDIF ; 
ENDIF ; 
IF ( DimensionElementExists ( '}Cubes' , vsStr) = 1 ) ; 
  ATTRPUTN ( 1, '}Cubes', vsStr , vsTempName ) ; 
  IF ( DimensionElementExists ( '}Cubes' , '}picklist_' | vsStr ) = 1 ) ; 
    ATTRPUTN ( 1, '}Cubes', '}picklist_' | vsStr , vsTempName ) ; 
  ENDIF ; 
  #Затягиваем все измерения куба
  d = 1 ; 
  WHILE ( d<=30 ) ; 
  vsDimm = TABDIM ( vsStr , d ) ; 
  IF ( vsDimm @<> '' ) ; 
    ATTRPUTN ( 1, '}Dimensions', vsDimm , vsTempName ) ; 
    IF ( DimensionElementExists ( '}Dimensions' , '}elementattributes_' | vsDimm ) = 1 ) ; 
      ATTRPUTN ( 1, '}Dimensions', '}elementattributes_' | vsDimm , vsTempName ) ; 
      ATTRPUTN ( 1, '}Cubes', '}elementattributes_' | vsDimm , vsTempName ) ; 
    ENDIF ; 
  ENDIF ; 
  d = d + 1 ; 
  END ;  
ENDIF ; 
IF ( DimensionElementExists ( '}Processes' , vsStr) = 1 ) ; 
  ATTRPUTN ( 1, '}Processes', vsStr , vsTempName ) ; 
  ExecuteProcess ( 'sys{ImportBlock' , 'pSubj' , vsStr , 'pMode' , 'generate' , 'pPathFrom' , pPathFrom ) ; 
ENDIF ; 
# есть слово конец
ELSE ; 
vsOstatok = '' ;
ENDIF ; 
ELSE ; 
vsOstatok = '' ;
ENDIF ; 
END ; 
ENDIF ; 

IF ( pMode @= '0' ) ; 


v1 = trim ( v1 ) ; 
# Пропуск закомментированных
IF ( SUBST ( v1 , 1 , 1 ) @= '#' ) ; 
  ItemSkip ; 
ENDIF ; 

vsOstatok = v1 ; 
WHILE ( vsOstatok @<> '' ) ; 
vnPointer = SCAN ( CHAR(39) , vsOstatok ) ; 
IF ( vnPointer > 0 ) ; 
vsOstatok = SUBST ( vsOstatok , vnPointer + 1 , 9999 ) ; 
vnPointer = SCAN ( CHAR(39) , vsOstatok ) ; 
IF ( vnPointer > 0 ) ; 
# есть слово начало
vsStr = SUBST ( vsOstatok , 1 , vnPointer - 1 ) ; 
vsOstatok = SUBST ( vsOstatok , vnPointer + 1 , 9999 ) ; 

IF ( DimensionElementExists ( '}Dimensions' , vsStr ) = 1 ) ; 
 ExecuteProcess ( 'sys{ImportBlock' , 'pSubj' , vsStr , 'pMode' , '2' , 'pPathFrom' , '/data/tm1models/data/', 'pPathTo' , '/data/tm1models/temp/hlkz_block/' ) ; 
 Textoutput ( '/data/tm1models/temp/0.txt' , v1 , numbertostring ( nrec ) , vsStr ) ; 
ENDIF ; 
IF ( DimensionElementExists ( '}Cubes' , vsStr) = 1 ) ; 
 ExecuteProcess ( 'sys{ImportBlock' , 'pSubj' , vsStr , 'pMode' , '3' , 'pPathFrom' , '/data/tm1models/data/', 'pPathTo' , '/data/tm1models/temp/hlkz_block/' ) ; 
 Textoutput ( '/data/tm1models/temp/0.txt' , v1 , numbertostring ( nrec ) ,  vsStr ) ; 
ENDIF ; 
IF ( DimensionElementExists ( '}Processes' , vsStr) = 1 ) ; 
 ExecuteProcess ( 'sys{ImportBlock' , 'pSubj' , vsStr , 'pMode' , '0' , 'pPathFrom' , '/data/tm1models/data/', 'pPathTo' , '/data/tm1models/temp/hlkz_block/' ) ; 
 Textoutput ( '/data/tm1models/temp/0.txt' , v1 , numbertostring ( nrec ) ,  vsStr ) ; 
ENDIF ; 
# есть слово конец
ELSE ; 
vsOstatok = '' ;
ENDIF ; 
ELSE ; 
vsOstatok = '' ;
ENDIF ; 
END ; 
ENDIF ; 

#Section Data
#****Begin: Generated Statements***
#****End: Generated Statements****

#Section Epilog
#****Begin: Generated Statements***
#****End: Generated Statements****

IF ( pMode @= 'generate' ) ; 
  ExecuteProcess ( 'sys{ImportBlock' , 'pTempDir' , pTempDir , 'pMode' , 'list' ) ; 
ENDIF ; 
```