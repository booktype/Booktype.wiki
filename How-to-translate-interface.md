# Translating Booktype interface

0. There are two components of Booktype to translate: *lib/booki* and *lib/booktypecontrol*.

1. Sign up for a Github account (if you don't have one already) and checkout the Booktype git repository. Make sure you're in the devel branch.

2. Create new locale directories (e.g. *locale/de/LC_MESSAGES/* for German) for each component.

3. Then in each component directory run the makemessages command, eg for German:

    django-admin.py makemessages -l de

   (You might have to install a few gettext packages first, before the above command will work).

   See 'Message files' on the page https://docs.djangoproject.com/en/1.4/topics/i18n/translation/

4. You should end up with two untranslated .po files:

    https://github.com/sourcefabric/Booktype/blob/devel/lib/booki/locale/de/LC_MESSAGES/django.po
    https://github.com/sourcefabric/Booktype/blob/devel/lib/booktypecontrol/locale/de/LC_MESSAGES/django.po

5. Update the header information in the commented part at the top of each file.

6. Load these .po files into (Poedit)[http://www.poedit.net/] and start translating. Enter the team contact information and language into your poedit *Edit -> Preferences and Catalog -> Settings*, they will be added to the file.

7. When you save in (Poedit)[http://www.poedit.net/], django.mo files will be compiled. Now 'git add' these .mo files and the .po files, and send a Github pull request to the Booktype team.