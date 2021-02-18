### What is it?

The AquaBlue theme that is provided by XMPie by default with every uStore installation, is a great theme and works perfectly fine, but one large hole is that the footer area is not editable in the backoffice theme editor. 

Virtually every store you create for your customers will need to have some company and contact information added to the footer, and because of this gap in the AquaBlue theme, you are forced to create your own custom theme, or resort to CSS and JavaScript hacks to add this basic information to the footer.

XMPie recognises this gap in the product, and intends to create a widget-like tool to enable entry of basic HTML code in various places of the storefront, including the footer. However, this will take time and in the meanwhile, customers without the skill, knowledge or capability to create a custom theme or use CSS and JavaScript to hack the AquaBlue theme are trapped.

The "AquaBlue With Footer" is a theme created by XMPie Training to help fill this gap until uStore offers a better solution out-of-the-box. 

### What's changed in the theme?

The "AquaBlue With Footer" theme is an exact copy of the standard AquaBlue theme, but with these additions:

* The footer area includes a logo and three columns of text (or links) that can be customized in uStore Admin via the theme editor.
* The footer area is responsive and changes display for mobile devices.
    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsFooterMobile.jpg "Desktop and Mobile Footer")
* There is a custom About Us page that can be customized to add additional information. Again, the headings and text of the About Us page can be edited in the theme editor.
* The "text" areas of the About Us page can include HTML code so you can add links, images and other basic HTML formatting to the About Us page.

### How to use features of the theme

* After installation, create a new test store, and on the Appearance tab of the store setup, select the "AquaBlue With Footer" theme.
* Save the new store, and select "Customize theme" from the "Store setting" drop-down.
* The theme editor will display two new sections:

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsEditor.jpg "uStore Theme Editor")
* About Us Setup allows you to change all the text of the page in three different sections. The "Text" areas can contain HTML code allowing you to have much more freedom to control the content and the way it is displayed. Yes, it would be nice to have an HTML editor display here, but this is only a temporary workaround until XMPie provides a better solution.

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsAddHTML.jpg "About Us Setup")
    * "Text 1", "Text 2" and "Text 3" areas can contain HTML code
    * To remove a heading or text area from the page, enter a space in the provided textbox.
* Footer Setup allows changing of all the text and logo elements. 

    ![Alt](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/AboutUsFooter.jpg "Footer Setup")
    * Each text line can have a link to internal or external URL if desired. If you don't want a link, leave the corresponding URL field empty and the corresponding text field will be displayed as text instead of a link.
    * URL could also be "mailto:user@company.com" to setup a link on an email address text line.
    * If you don't want one of the provided text lines, enter a space in the provided textbox.

### How do you get it?

There are two parts to the "AquaBlue With Footer" theme:

1. You can download the theme package for your uStore version here:
    * [Download for uStore v13.2](https://github.com/xmpie-users/uStore-js/blob/master/themes/AquaBlueWithFooter/v13.2/AquaBlueWithFooter.zip)
2. In order to display the new section and field names in the theme editor, there is a SQL script (provided below) to run on the SQL server used by the uStore.

### How do you install the Theme? (for the first time on a server)
* Download the theme for your uStore version.
* Login to your uStore admin and go to Presets -> Theme Management.
* Click "New Theme" and upload the zip file.
* Run the SQL Script (provided below) to add the resource texts needed in the theme editor.
* Restart IIS on the uStore server by running "iisreset" in a command prompt, or using the IIS control panel to stop/start the service, or reboot the server. (This is needed to get uStore admin to re-read in the resources texts from the database.)

### How do you update/replace the Theme? (to update the theme after a uStore upgrade)
* Download the theme for your new uStore version.
* Login to your uStore admin and go to Presets -> Theme Management.
* Select "A Piece of Cake NG v2" and click "Replace" and upload the new zip file.
(Note: re-running the SQL and restarting IIS is not required when updating.)

### SQL script required for first time installation only

Note that XMPie does not recommend customers to directly touch the SQL database. If you are not comfortable with SQL, please request XMPie Support to verify and run the script for you. If you decide to go ahead, please take a backup of the uStore SQL database before making any changes.

````sql
use uStore
-- This script adds rows to the uStore database Resources and ResourceCulture tables to support the
-- following StringIDs that are used by the uStore Theme Editor for the custom "AquaBlue With Footer" theme.


declare @locs table([id] int identity(1,1), name nvarchar(50), [en-US] nvarchar(200), [en-GB] nvarchar(200), [de-DE] nvarchar(200), [es-ES] nvarchar(200), [fr-FR] nvarchar(200), [ja-JP] nvarchar(200), [nl-NL] nvarchar(200), [pt-BR] nvarchar(200))

insert into @locs ([name],                                           [en-US],                              [en-GB],                              [de-DE],                                 [es-ES],                                  [fr-FR],                                      [ja-JP],                              [nl-NL],                                [pt-BR])
select            'ThemeEditor_FooterSetupName',                     'Footer Setup',                       'Footer Setup',                       'Fußzeile einrichten',                   'Configuraciones de pie de página',       'Configuration du pied de page',              N'フッターの設定',                           'Instellingen voor voettekst',          'Configuração de rodapé' union
select            'ThemeEditor_FooterSectionName-column1',           'Column 1',                           'Column 1',                           'Spalte 1',                              'Columna 1',                              'Colonne 1',                                  N'列1',                                'Kolom 1',                              'Coluna 1' union
select            'ThemeEditor_FooterSectionName-column2',           'Column 2',                           'Column 2',                           'Spalte 2',                              'Columna 2',                              'Colonne 2',                                  N'列2',                                'Kolom 2',                              'Coluna 2' union
select            'ThemeEditor_FooterSectionName-column3',           'Column 3',                           'Column 3',                           'Spalte 3',                              'Columna 3',                              'Colonne 3',                                  N'列3',                                'Kolom 3',                              'Coluna 3' union
select            'ThemeEditor_AboutUsSetupName',                    'About Us Setup',                     'About Us Setup',                     'Über uns Setup',                        'Acerca de nosotros',                     'À propos de nous',                           N'私たちについてセクション',                     'Over ons sectie',                      'Seção Sobre nós' union
select            'ThemeEditor_AboutUsSectionName-section1',         'Section 1',                          'Section 1',                          'Abschnitt 1',                           'Sección 1',                              'Section 1',                                  N'セクション1',                            'Sectie 1',                             'Seção 1' union
select            'ThemeEditor_AboutUsSectionName-section2',         'Section 2',                          'Section 2',                          'Abschnitt 2',                           'Sección 2',                              'Section 2',                                  N'セクション2',                            'Sectie 2',                             'Seção 1' union
select            'ThemeEditor_AboutUsSectionName-section3',         'Section 3',                           'Section 3',                          'Abschnitt 3',                           'Sección 3',                              'Section 3',                                  N'セクション3',                            'Sectie 3',                             'Seção 1' union
select            'footer-logo-title',                               'Footer Logo',                        'Footer Logo',                        'Fußzeile Logo',                         'Logotipo de pie de página',              'Logo de pied de page',                       N'フッターのロゴ',                           'Logo voettekst',                       'Logotipo do rodapé' union
select            'footer-logo-link',                                'Footer Logo Link URL',               'Footer Logo Link URL',               'URL-Link zum Fußzeilenlogo',            'Enlace URL del logotipo de pie de página','Lien URL du logo du pied de page',          N'フッターロゴURLリンク',                      'URL-link van voettekstlogo',           'Link do URL do logotipo do rodapé' union
select            'footer-logo-link-hint',                           'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                         'Entrez une URL',                            N'URLを入力してください',                     'Typ een URL',                          'Digite um URL' union
select            'footer-logo-link-description',                    'e.g. http://www.company.com',        'e.g. http://www.company.com',        'z.B. http://www.company.com',           'por ej. http://www.company.com',         'Par exemple : http://www.company.com',       N'例: http://www.company.com',        'bijv. http://www.company.com',          'por exemplo: http://www.company.com' union
select            'footer-column1-header-title',                     'Heading',                            'Heading',                            'Überschrift',                           'Bóveda',                                 'Titre',                                      N'見出し',                              'Titel',                                'Título' union
select            'footer-column1-row1-title',                       'Text Line 1',                        'Text Line 1',                        'Textzeile 1',                           'Línea de texto 1',                       'Ligne de texte 1',                           N'テキスト行1',                            'Tekstregel 1',                         'Linha de texto 1' union
select            'footer-column1-row1-link-title',                  'URL Line 1',                         'URL Line 1',                         'URL-Zeile 1',                           'URL línea 1',                            'URL ligne 1',                                N'URL行1',                             'URL-regel 1',                          'Linha 1 do URL' union
select            'footer-column1-row1-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                     'Typ een URL',                          'Digite um URL' union
select            'footer-column1-row1-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column1-row2-title',                       'Text Line 2',                        'Text Line 2',                        'Textzeile 2',                           'Línea de texto 2',                       'Ligne de texte 2',                           N'テキスト行2',                             'Tekstregel 2',                        'Linha de texto 2' union
select            'footer-column1-row2-link-title',                  'URL Line 2',                         'URL Line 2',                         'URL-Zeile 2',                           'URL línea 2',                            'URL ligne 2',                                N'URL行2',                             'URL-regel 2',                          'Linha 1 do 2' union
select            'footer-column1-row2-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                      'Typ een URL',                          'Digite um URL' union
select            'footer-column1-row2-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column1-row3-title',                       'Text Line 3',                        'Text Line 3',                        'Textzeile 3',                           'Línea de texto 3',                       'Ligne de texte 3',                           N'テキスト行3',                             'Tekstregel 3',                        'Linha de texto 3' union
select            'footer-column1-row3-link-title',                  'URL Line 3',                         'URL Line 3',                         'URL-Zeile 3',                           'URL línea 3',                            'URL ligne 3',                                N'URL行3',                             'URL-regel 3',                          'Linha 1 do 3' union
select            'footer-column1-row3-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                     'Typ een URL',                          'Digite um URL' union
select            'footer-column1-row3-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column2-header-title',                     'Heading',                            'Heading',                            'Überschrift',                           'Bóveda',                                 'Titre',                                      N'見出し',                              'Titel',                                'Título' union
select            'footer-column2-row1-title',                       'Text Line 1',                        'Text Line 1',                        'Textzeile 1',                           'Línea de texto 1',                       'Ligne de texte 1',                           N'テキスト行1',                             'Tekstregel 1',                        'Linha de texto 1' union
select            'footer-column2-row1-link-title',                  'URL Line 1',                         'URL Line 1',                         'URL-Zeile 1',                           'URL línea 1',                            'URL ligne 1',                                N'URL行1',                             'URL-regel 1',                          'Linha 1 do 1' union
select            'footer-column2-row1-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                     'Typ een URL',                          'Digite um URL' union
select            'footer-column2-row1-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column2-row2-title',                       'Text Line 2',                        'Text Line 2',                        'Textzeile 2',                           'Línea de texto 2',                       'Ligne de texte 2',                           N'テキスト行2',                            'Tekstregel 2',                         'Linha de texto 2' union
select            'footer-column2-row2-link-title',                  'URL Line 2',                         'URL Line 2',                         'URL-Zeile 2',                           'URL línea 2',                            'URL ligne 2',                                N'URL行2',                             'URL-regel 2',                          'Linha 1 do 2' union
select            'footer-column2-row2-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                     'Typ een URL',                          'Digite um URL' union
select            'footer-column2-row2-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column2-row3-title',                       'Text Line 3',                        'Text Line 3',                        'Textzeile 3',                           'Línea de texto 3',                       'Ligne de texte 3',                           N'テキスト行3',                            'Tekstregel 3',                         'Linha de texto 3' union
select            'footer-column2-row3-link-title',                  'URL Line 3',                         'URL Line 3',                         'URL-Zeile 3',                           'URL línea 3',                            'URL ligne 3',                                N'URL行3',                            'URL-regel 3',                           'Linha 1 do 3' union
select            'footer-column2-row3-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                     'Typ een URL',                          'Digite um URL' union
select            'footer-column2-row3-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column3-row1-title',                       'Text Line 1',                        'Text Line 1',                        'Textzeile 1',                           'Línea de texto 1',                       'Ligne de texte 1',                           N'テキスト行1',                            'Tekstregel 1',                         'Linha de texto 1' union
select            'footer-column3-row1-link-title',                  'URL Line 1',                         'URL Line 1',                         'URL-Zeile 1',                           'URL línea 1',                            'URL ligne 1',                                N'URL行1',                            'URL-regel 1',                            'Linha 1 do 1' union
select            'footer-column3-row1-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                     'Typ een URL',                          'Digite um URL' union
select            'footer-column3-row1-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column3-row2-title',                       'Text Line 2',                        'Text Line 2',                        'Textzeile 2',                           'Línea de texto 2',                       'Ligne de texte 2',                           N'テキスト行2',                            'Tekstregel 2',                         'Linha de texto 2' union
select            'footer-column3-row2-link-title',                  'URL Line 2',                         'URL Line 2',                         'URL-Zeile 2',                           'URL línea 2',                            'URL ligne 2',                                N'URL行2',                            'URL-regel 2',                           'Linha 1 do 2' union
select            'footer-column3-row2-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                    'Typ een URL',                           'Digite um URL' union
select            'footer-column3-row2-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'footer-column3-row3-title',                       'Text Line 3',                        'Text Line 3',                        'Textzeile 3',                           'Línea de texto 3',                       'Ligne de texte 3',                           N'テキスト行3',                            'Tekstregel 3',                        'Linha de texto 3' union
select            'footer-column3-row3-link-title',                  'URL Line 3',                         'URL Line 3',                         'URL-Zeile 3',                           'URL línea 3',                            'URL ligne 3',                                N'URL行3',                            'URL-regel 3',                           'Linha 1 do 3' union
select            'footer-column3-row3-link-hint',                   'Type a URL',                         'Type a URL',                         'Geben Sie eine URL ein',                'Escribe una URL',                        'Entrez une URL',                             N'URLを入力してください',                    'Typ een URL',                           'Digite um URL' union
select            'footer-column3-row3-link-description',            'e.g. /product/10/ or http://www.company.com','e.g. /product/10/ or http://www.company.com','z.B. /Produkt/10/ oder http://www.company.com','por ej. /producto/10/ o http://www.company.com','Par exemple : /produit/10/ ou http://www.company.com',N'例: /product/10/ または http://www.company.com','bijv. /product/10/ of http://www.company.com','por exemplo: /produto/10/ ou http://www.company.com' union
select            'aboutus-title',                                   'Page title',                         'Page title',                         'Seitentitel',                           'Título de la página',                    'Titre de la page',                           N'ページタイトル',                          'Pagina titel',                          'Título da página' union
select            'aboutus-section1-header',                         'Heading 1',                          'Heading 1',                          'Überschrift 1',                         'Título 1',                               'Titre 1',                                    N'見出し1',                             'Koptekst 1',                            'Cabeçallho 1' union
select            'aboutus-section2-header',                         'Heading 2',                          'Heading 2',                          'Überschrift 2',                         'Título 2',                               'Titre 2',                                    N'見出し2',                             'Koptekst 2',                            'Cabeçallho 2' union
select            'aboutus-section3-header',                         'Heading 3',                          'Heading 3',                          'Überschrift 3',                         'Título 3',                               'Titre 3',                                    N'見出し3',                             'Koptekst 3',                            'Cabeçallho 3' union
select            'aboutus-section1-text',                           'Text 1',                             'Text 1',                             'Text 1',                                'Texto 1',                                'Texte 1',                                    N'テキスト1',                             'Tekst 1',                               'Texto 1' union
select            'aboutus-section2-text',                           'Text 2',                             'Text 2',                             'Text 2',                                'Texto 2',                                'Texte 2',                                    N'テキスト2',                             'Tekst 2',                               'Texto 2' union
select            'aboutus-section3-text',                           'Text 3',                             'Text 3',                             'Text 3',                                'Texto 3',                                'Texte 3',                                    N'テキスト3',                             'Tekst 3',                               'Texto 3'

declare @prefix nvarchar(10)
declare @i int
declare @cnt int
declare @name nvarchar(50)
declare @stringId nvarchar(60)

select	@prefix = 'cust',
		@i = min(id) - 1, 
		@cnt = count(*) from @locs

while @i < @cnt
begin
     select @i = @i + 1
	 select @name = name from @locs where id = @i

set @stringId = @prefix + '_' + @name

IF NOT EXISTS (SELECT * FROM [dbo].[Resource] WHERE StringID = @stringId)
BEGIN

DECLARE @ResourceID INT
		,@ResourcesCultureID INT		
		,@LocalizedText_en_US nvarchar(4000)
		,@LocalizedText_en_GB nvarchar(4000)
		,@LocalizedText_de_DE nvarchar(4000)
		,@LocalizedText_es_ES nvarchar(4000)
		,@LocalizedText_fr_FR nvarchar(4000)
		,@LocalizedText_ja_JP nvarchar(4000)
		,@LocalizedText_nl_NL nvarchar(4000)
		,@LocalizedText_pt_BR nvarchar(4000)
		,@Project varchar(60)
		,@Page varchar(100)
		,@Control varchar(50)
		,@Property varchar(50)
		,@ApplicationTypeID int

SELECT @ResourceID = MIN(ResourceID + 1) FROM [dbo].[Resource] t1
WHERE not exists (SELECT * FROM [dbo].[Resource] t2 WHERE t1.ResourceID + 1 = t2.ResourceID)
	AND ResourceID >= 15000 

IF @ResourceID IS NULL BEGIN SET @ResourceID = 15000; END

SET @ResourcesCultureID = @ResourceID;
SET @ApplicationTypeID = 2; --admin=2 customer=1
SET @Project =  NULL;
SET @Page = NULL;
SET @Control = NULL;
SET @Property = NULL;

-- localized values
SELECT @LocalizedText_en_US = [en-US] from @locs where id = @i;
SELECT @LocalizedText_en_GB = [en-GB] from @locs where id = @i;
SELECT @LocalizedText_de_DE = [de-DE] from @locs where id = @i;
SELECT @LocalizedText_es_ES = [es-ES] from @locs where id = @i;
SELECT @LocalizedText_fr_FR = [fr-FR] from @locs where id = @i;
SELECT @LocalizedText_ja_JP = [ja-JP] from @locs where id = @i;
SELECT @LocalizedText_nl_NL = [nl-NL] from @locs where id = @i;
SELECT @LocalizedText_pt_BR = [pt-BR] from @locs where id = @i;

-- Add rows to [dbo].[Resource]
SET IDENTITY_INSERT [dbo].[Resource] ON
INSERT INTO [dbo].[Resource] 
	([ResourceID], 
	[Project], 
	[Page], 
	[Control], 
	[Property], 
	[StringID],
	[ApplicationTypeID]) 
VALUES (@ResourceID, @Project, @Page, @Control, @Property, @StringID, @ApplicationTypeID)
SET IDENTITY_INSERT [dbo].[Resource] OFF

-- Add en-US rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
	([ResourceID], 
	[CultureID], 
	[LocalizedText]) 
VALUES (@ResourceID, 1, @LocalizedText_en_US)

-- Add en-GB rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
      ([ResourceID], 
      [CultureID], 
      [LocalizedText]) 
VALUES (@ResourceID, 8, @LocalizedText_en_GB)

-- Add de-DE rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
      ([ResourceID], 
      [CultureID], 
      [LocalizedText]) 
VALUES (@ResourceID, 3, @LocalizedText_de_DE)

-- Add es-ES rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
      ([ResourceID], 
      [CultureID], 
      [LocalizedText]) 
VALUES (@ResourceID, 5, @LocalizedText_es_ES)

-- Add fr-FR rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
      ([ResourceID], 
      [CultureID], 
      [LocalizedText]) 
VALUES (@ResourceID, 2, @LocalizedText_fr_FR)

-- Add ja-JP rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
      ([ResourceID], 
      [CultureID], 
      [LocalizedText]) 
VALUES (@ResourceID, 4, @LocalizedText_ja_JP)

-- Add nl-NL rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
      ([ResourceID], 
      [CultureID], 
      [LocalizedText]) 
VALUES (@ResourceID, 6, @LocalizedText_nl_NL)

-- Add pt-BR rows to [dbo].[ResourcesCulture]
INSERT INTO [dbo].[ResourcesCulture] 
      ([ResourceID], 
      [CultureID], 
      [LocalizedText]) 
VALUES (@ResourceID, 7, @LocalizedText_pt_BR)

END
end
````

### How do you get support for this theme?

The "AquaBlue With Footer" theme was not created by XMPie R&D / Products team, and so the official XMPie support channel may or may not help, depending on the problem you have. If you have questions or problems that support cannot help with, please try asking via the [XMPie Users Google Group](https://groups.google.com/forum/#!forum/xmpie-users).