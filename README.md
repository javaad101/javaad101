# Javaad Ali

The ability to manipulate abstractions is the better part of what we call "intelligence." Here, we wish to provide machines with abstractions that can be manipulated in ways that are useful to us. 

The repositories presented below are principally concerned with the development of symbols that can be manipulated in ways that are useful to us. Utility is measured with respect to a particular objective. 

### Tax
For questions relating to United States federal income tax considerations, relevant symbols include `Person`, `Claim` and `Transaction`.

#### `Person`

- `Owner`
- `Location`
- `EntityLegalForm`


A `Person` must have the property that, with respect to each (a) moment in time, one is able to provide (b) the name of its owner, (c) a legal form and (c) a location. 

Moments in time are expressed as ISO 8601. 

Legal forms come from ISO 20275.

Places come from ISO 3166. 

###### `Residency`
`Residency` is a conclusion. It is computed from the location of a `Person` over certain intervals of time. 

###### `EntityClassification`
`EntityClassification` is a conclusion. It is determination of law that is made on the basis of facts that include 




#### `Claim`
Abstractions in the nature of `Claim`s include anything that might be shown on a balance sheet. The word `Claim` is used because we do not wish to force conclusions upon the machine. The statement that a claim is an "asset" or a "liability" is a conclusion. We would like for our machines to learn to make these conclusions.

#### `Transaction`
A `Transaction` is an occurrence the effect of which is a change in the interest held by a `Person` in a particular `Claim`. `Transaction` concepts often implicate calendar computations. 




## Capital Markets 
| Repository | Summary |
| :--- | :--- |
| **[SECFormStore](https://github.com/javaad101/SECFormStore)** | A taxonomy of forms upon which documents have been or may be filed with the SEC. |
| **[SECDatasetBuilder](https://github.com/javaad101/SECDatasetBuilder)** | Create a database on demand |
| **[EDGARExhibits](https://github.com/javaad101/EDGARExhibits)** | A routine for downloading and classifying exhibits from every registration statement filed at any point since January 1, 2020. ([macOS/iOS client](https://github.com/javaad101/EDGARExhibitsConsole)). |


## Tax
| Repository | Summary |
| :--- | :--- |
| **[26 U.S.C.](https://github.com/javaad101/TaxData)** | The Internal Revenue Code of 1986, as amended and current as of November, 2026, together with the related Code of Federal Regulations applicable thereto, as amended and current as of November, 2026. |
| **[ISO20275](https://github.com/javaad101/ISO20275)** | A list of the entity types that exist in a given jurisdiction, for all entity-creating jurisdictions around the world.  Treas. Reg. § 301.7701. |

