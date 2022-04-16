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
#Section Prolog
#****Begin: Generated Statements***
#****End: Generated Statements****

psubj = lower (psubj) ;

NumericGlobalVariable ( 'nrec' ) ; 

nrec = nrec + 1 ; 

DatasourceType = 'CHARACTERDELIMITED' ; 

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
```