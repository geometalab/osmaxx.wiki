# Architecture

## Osmaxx deployment
[![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/Deployment.png)](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/Deployment.png)

## Data conversion service deployment
[![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/DataConversionServiceDeployment.png)](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/DataConversionServiceDeployment.png)

## Used tools and the data flows between them
[![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/data%20flows%20and%20tools.png)](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/data%20flows%20and%20tools.png)

## Domain model (Django web application)
[![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/Domain.png)](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/Domain.png)

## Excerpt converter
[![](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/ExcerptConverterArchitecture.png)](https://raw.githubusercontent.com/geometalab/osmaxx-wiki-vault/master/ExcerptConverterArchitecture.png)

### Excerpt types
Excerpts come in several variants/types:
* Visibility
  * Public
  * Private (only visible to user that created them)
* Bounding geometry
  * from DB (for user-defined bounding boxes)
  * from `.poly` file (always public; semi-automatically generated from OSM data; for system-defined administrative areas like countries, counties, provinces)

We decided not to subclass the `Excerpt` model for that. Instead the type is determined from the attributes.