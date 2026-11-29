# Javaad Ali

The ability to manipulate abstractions is the better part of what we call "intelligence." Here, we wish to provide machines with abstractions that can be manipulated in ways that are useful to us. 

The repositories presented below are principally concerned with the development of symbols that can be manipulated in ways that are useful to us. Utility is measured with respect to a particular objective. 

### Tax
For questions relating to United States federal income tax considerations, relevant symbols include `Person`, `Claim` and `Transaction`.

#### `Person`

- `Person`
- `Residency`
- `Ownership`
- `Entity`
- `Control`
- `EntityClassification`


United States federal income tax considerations generally relate in some way to a person and to determinations that are to be made in respect of such person. Determinations that are made in relation to a person are generally calendar-based computations. 

##### `Person`
A `Person` concept/symbol was needed. Since the "person" of interest is almost always a juridical person and not a natural person, there was a need for this `Person` concept to hold information as to the identity of its `owner`. Since the `owner` will itself be of type `Person`, `owners` was developed as an array of `Person` objects. 

##### `Ownership`
The concept of `Ownership` was thus developed separately. 

##### `Residency`
The `Residency` concept was also developed separately. `Residency` related determinations are heavily calendar-based. Calendar computations are useful in many contexts and are therefore developed independently.

##### `Entity`
An `Entity` concept was constructed as an interaction between the `Person` concept and the `Ownership` concept. 

##### `Control`
The interaction between three concepts--`Entity`, `Ownership` and `Person`-- are captured in a `Control` concept. 

##### `EntityClassification`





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

