## Introduction

SSQL is a declarative query language for [semi structured data](https://en.wikipedia.org/wiki/Semi-structured_data). The design goal of SSQL is *simple, clear, expressive with just enough features*. 

Why not SQL? SQL users have the data model and breadth of knowledge from RDMBS background. Querying semi structured data requires only a subset of SQL, it would be lack of *clarity* to user which features are supported, which are not. The underlying data model, semi structured vs structured (tabular format), also makes SQL hard to express predicates on filtering nested fields in semi structured data.

SSQL is inspired by [Datalog](https://en.wikipedia.org/wiki/Datalog), [Datomic](http://www.learndatalogtoday.org/) and [Rego](https://www.openpolicyagent.org/docs/latest/policy-language/). Please refer to railroad diagram at the bottom of this page for syntax grammar.

## Data model
*Document* is the basic entity in semi structure data. Use `/` as path selector to traverse document hierarchy structure. In SSQL, all predicates will match on the root of *document*. Path `/geolocation/type` of the sample JSON doc will have value `Point`, with `[/geolocation/type contain('Point')]` would find this document.
```json
{
   "date" : 20110101,
   "name" : "Thika",
   "id" : "54493",
   "nametype" : "Valid",
   "geolocation" : {
      "type" : "Point",
      "coordinates" : [
         37.15028,
         -1.00278
      ]
   }
}
```
## Basic syntax
```
find $id where [/date timeframe(20110101, 20111231)][$pt /geolocation/type contain('Point')][$id /id]
```
This is a SSQL statement to retrieve `id` of documents that `/geolocation/type` contains `Point` and `/date` between `20110101` and `20111231`. `find`, `where` are SSQL key word. `timeframe`, `contain` are operators. `[]` represents a `tuple`. There are three parts in `tuple`, *alias*, *path selector* and *predicate*. By default, `tuple` in `where` clause is `AND`, use `{}` for `OR` logic.
| type | description |
| ---- | ----------- |
| *path selector* | uses `/` leads to a field in document hierarchy structure |
| *alias* | `$` name of the field path, can be used in `find`, `group-by`, `order-by`  |
| *predicate* | filtering constraint consists of operator, operands or nested `tuple` |
```
        path selector                          
      ──────────────────                       
 [$pt /geolocation/type contain('Point')]      
  ───                    ───────────────       
 alias                      predicate             
```
There are three forms `tuple`, 
| form | example | description |
| ---- | ------- | ----------- |
| `alias` `path` `predicate` | `[$pt /geolocation/type contain('Point')]` | find documents where `/geolocation/type`'s value contains `Point`, `$pt` can be referred in `find` or `order-by` |
| `alias`, `path` | `[$id /id]` | `$id` can be referred in `find` or `order-by` |
| `path`, `predicate` | `[/date timeframe(20110101, 20111231)]` | only filtering document on the predicate, the field value will not be used in `find` or `order-by` |
## `OR`
To express `OR` logic, surround `tuple` with `{}`. By default, every `tuple` is `AND`. 
```
find $id where [$id /id]{[/nameType contain('coordinates')][/nameType contain('Valid')]}
```
The above query would return `id` of the document where `/nameType` contains `coordinates OR Valid`, the other option would be use `in` operator
```
find $id where [$id /id][/nameType in('coordinates', 'Valid')]
```
## nested filter
The nested query will be in the following form. note: the predicate logic condition is `AND`
```                            
 [/parent [/child_1 predicate] 
          [/child_2 predicate] 
 ]
``` 
Semi structured data often contains nested data in an array. An example JSON document like following
```json
{
   "geo" : [
      {
        "type" : "Point",
        "value" : "reclat",
      },
      {
        "type" : "Area",
        "value" : "reclat",
      },
   ]
}
```
SSQL statement would find document where it contains `{ "type" : "Point", "value" : "reclat"}` as one element in an array.
```
find $doc where [$a /][/geo [/type contain('Point')][/value contain('reclat')]]
```
## special operators `timeframe` `key`
| operator| example | operand type | description |
| ------- | ------- | ------------ | ----------- |
| timeframe | `[$ts /startTime timeframe(1838383, 1838384)]` | integer | `timeframe` instructs query executor to find all qualified index files within the provided range |
| key | `[$tid /tid key('value')]` | string | `key` instructs query executor   |

## operators
| operator| example | operand type | description |
| ------- | ------- | ------------ | ----------- |
| eq | `[$num /ti/price eq(1.5)]`| integer, float | | 
| in | `[ ]` | integer, float, string | |
| lt | `[$num /ti/price lt(1.5)]`| integer, float | | 
| le | `[$num /ti/price le(1.5)]`| integer, float | | 
| gt | `[$num /ti/price gt(1.5)]`| integer, float | | 
| ge | `[$num /ti/price ge(1.5)]`| integer, float | | 
| between | `[$num /ti/price between(1, 2)]`| integer, float | | 
| contain | `[$tid /tid contain('value')]` | string | full text search operator  |
| exist | `[$tid /tid exist]` | n/a | find documents has `path` |

## `contain`: case sensitive full text search operator 
| operator| example | description |
| ------- | ------- | ----------- |
| pattern search | `[/ti/type contain('route')]` | match `router`, `routeways`, but not `Router` |
| exact match | `[/ti/type contain('^route$')]` | match `route` only |
| wild card search | `[ti/type contain('rou*e')` | match `route`, `troublesome` | 
 
## Syntax Railroad diagram

```
                                                                                                        ┌─┐ ┌─────┐                            
 .─────.                                                                                              ┌─│,├─┤float├─┐                          
( begin )                           ┌────┐┌─┐ ┌─────┐ ┌─┐ ┌───┐ ┌─┐              ┌─────┐              │ └─┘ └─────┘ │                          
 `─────'                         ┌──│part├┤(├─┤$name├─┤,├─┤int├─┤)│──┐           │avg  │              │             │                          
    │           ┌────────┐ ┌─┐   │  └────┘└─┘ └─────┘ └─┘ └───┘ └─┘  │  ┌─┐      │min  │  ┌─┐ ┌─────┐ │             │ ┌─┐                      
    │      ┌───▶│group-by├─┤(│──┬┤                                   ├┬─│)├───┬──│max  ├──┤(├─┤$name├─┴─────────────┴─┤)│───┬───┐              
    │      │    └────────┘ └─┘  ││              ┌─────┐              ││ └─┘   │  │sum  │  └─┘ └─────┘                 └─┘   │   │              
    │      │                    │└──────────────│$name│──────────────┘│       │  │count│                                    │   │              
    ▼      │                    │               └─────┘               │       │  │pctl │                                    │   │              
 ┌────┐    │                    │                                     │       │  └─────┘                                    │   │       ┌─────┐
 │find│────┤                    │                 ┌─┐                 │       │                     ┌─┐                     │   ├──────▶│where│
 └────┘    │                    └─────────────────│,├─────────────────┘       └─────────────────────┤,├─────────────────────┘   │       └──┬──┘
           │                                      └─┘                                               └─┘                         │          │   
           │                                                                                                                    │          │   
           │                                                                                                                    │          │   
           │                                                    ┌─────┐                                                         │          │   
           │                                                 ┌──│$name│──┐                                                      │          │   
           │                                                 │  └─────┘  │                                                      │          │   
           └────────────────────────────────────────────────▶│    ┌─┐    ├──────────────────────────────────────────────────────┘          │   
                                                             └────│,│────┘                                                                 │   
                                                                  └─┘                                                                      │   
          ┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘   
          │                             ┌─────┐ ┌──────────────────┐                                                                           
          │                          ┌──│$name├─┤/root/parent/child│─────────────────────┐                                                     
          │                          │  └─────┘ └──────────────────┘                     │                                                     
          │                      ┌─┐ │  ┌─────┐ ┌──────────────────┐ ┌──┐ ┌─┐┌─────┐┌─┐  │  ┌─┐                                                
          │          ┌───────────│[├─┼──│$name├─┤/root/parent/child├─┤op├─┤(├┤param├┤)│──┼──│]│───────────┐                                    
          │          │           └─┘ │  └─────┘ └──────────────────┘ └──┘ └─┘└─────┘└─┘  │  └─┘           │                                    
          │          │               │          ┌──────────────────┐ ┌──┐ ┌─┐┌─────┐┌─┐  │                │                                    
          │          │               └──────────┤/root/parent/child├─┤op├─┤(├┤param├┤)├──┘                │                                    
          │          │                          └──────────────────┘ └──┘ └─┘└─────┘└─┘                   │                                    
          └──────▲──▶┤                                                                                    ├──┬────────┐                        
                 │   │                  ┌─────┐ ┌──────────────────┐                                      │  │        │                        
                 │   │               ┌──│$name├─┤/root/parent/child│─────────────────────┐                │  │        │                        
                 │   │               │  └─────┘ └──────────────────┘                     │                │  │        │                        
                 │   │   ┌─┐     ┌─┐ │  ┌─────┐ ┌──────────────────┐ ┌──┐ ┌─┐┌─────┐┌─┐  │  ┌─┐      ┌─┐  │  │        │                        
                 │   └───│{├──▲──│[├─┼──│$name├─┤/root/parent/child├─┤op├─┤(├┤param├┤)│──┼──│]├──┬──▶│}│──┘  │        │                        
                 │       └─┘  │  └─┘ │  └─────┘ └──────────────────┘ └──┘ └─┘└─────┘└─┘  │  └─┘  │   └─┘     │        │                        
                 │            │      │          ┌──────────────────┐ ┌──┐ ┌─┐┌─────┐┌─┐  │       │           │        │                        
                 │            │      └──────────┤/root/parent/child├─┤op├─┤(├┤param├┤)├──┘       │           │        │                        
                 │            │                 └──────────────────┘ └──┘ └─┘└─────┘└─┘          │           │        │                        
                 │            │                                                                  │           │        │                        
                 │            └──────────────────────────────────────────────────────────────────┘           │        │                        
                 │                                                                                           │        │                        
                 └───────────────────────────────────────────────────────────────────────────────────────────┘        │                        
                                                                                                                      │                        
          ┌───────────────────────────────────────────────────────────────────────────────────────────────────────────┘                        
          │                                                                                                                                    
          │                                                                                                                                    
          │                                                                                                                    .─────.         
          └──────┬─────────────────────────────────────────▲─────────────┬───────────────────▲───────────────────────────────▶(  end  )        
                 │                                         │             │                   │                                 `─────'         
                 │                                         │             │                   │                                                 
                 │                            ┌─────┐      │             │                   │                                                 
                 │                          ┌─┤asc  ├─┐    │             │                   │                                                 
                 │                          │ │desc │ │    │             │                   │                                                 
                 │     ┌────────┐  ┌─────┐  │ └─────┘ │    │             │    ┌─────────┐    │                                                 
                 └────▶│order-by├─▲┤$name├──┴─────────┴─┬──┘             └───▶│limit int│────┘                                                 
                       └────────┘ │└─────┘              │                     └─────────┘                                                      
                                  │        ┌─┐          │                                                                                      
                                  └────────│,│──────────┘                                                                                      
                                           └─┘                                                                                                                                                                                                                                                                                                                                                                                                                                                                         
```