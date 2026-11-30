---
title: "Updated: How to convert Markdown to Shun manuscript format Using Pandoc"
date: 2026-11-30T10:17:48.000Z
permalink: /posts/shun/
redirect_from: /posts/5926
tags:
  - blog and journal
  - guides
---

This has been updated with templates to download, better links, better commands, and some extra optional advanced configuration tutorials.

## Introduction.

[I love Markdown.](https://www.markdownguide.org/basic-syntax) I love it so much that I’ve adapted my whole workflow around it! [From writing fiction podcast scripts](/posts/5913) to drafting blog posts, it’s just pure plain text, and I love it because it’s so portable and universal.

I wanted to write Markdown manuscripts and then convert them to [Shun format industry standard documents.](https://www.shunn.net/format/) In short, I’ve figured out how to do it, but it’s a very involved process. If just opening up Word or otherwise works for you, do that. Seriously, don’t try to adopt this workflow unless you really, really, love writing in Markdown as much as I do.

Because I’m a Windows user, the below is going to be Windows focused.

I write all my stuff in Markdown and then convert it to other formats using Pandoc. This way, my work is very portable, and I don’t have to transfer every single Macro to new computers. Text files are much smaller than document files so they don’t take up space in my cloud drives.

## Downloading my templates instead of doing all the below.

[You can also find other Shun Manuscript templates on this website](https://pandoc-templates.org/)

[I made all the Pandoc templates you will need, here](https://github.com/rkingett/writertools/archive/refs/heads/main.zip) so it is far easier to download my templates and [then put the downloaded templates in your Pandoc data directory](https://pandoc.org/MANUAL.html#option--data-dir)

[If you’d rather use templates for Word instead of writing in Markdown, Shun made templates](https://www.shunn.net/format/templates.html) and [I made modern versions of his templates for Word](https://github.com/rkingett/writertools/tree/8a7a4cda92ad337bb5efecb512643a681b179fa8/Microsoft%20Word%20related)

[After downloading my custom templates](https://github.com/rkingett/writertools/archive/refs/heads/main.zip) just move all the Pandoc templates to your Pandoc data directory and then you are finished! Now you can convert without making these templates yourself.

If you want one command that will download all of my templates, use the below command to download Pandoc, make a Pandoc data folder, then download all the pre made templates into that folder with everything set as the default so you never have to specify anything, ever.

```
winget install -e --id JohnMacFarlane.Pandoc --accept-package-agreements --accept-source-agreements; $d = "$env:APPDATA\pandoc"; New-Item -ItemType Directory -Path "$d\templates" -Force | Out-Null; @{ "reference.docx" = "https://github.com/rkingett/writertools/blob/8a7a4cda92ad337bb5efecb512643a681b179fa8/Pandoc%20templates/novel.docx"; "templates\default.openxml" = "https://github.com/rkingett/writertools/blob/1e65de83b1bfae1a6dca7d4265cb327072b25feb/Pandoc%20templates/shunn.openxml"; "story.docx" = "https://github.com/rkingett/writertools/blob/8a7a4cda92ad337bb5efecb512643a681b179fa8/Pandoc%20templates/story.docx"; "reference.odt" = "https://github.com/rkingett/writertools/blob/8a7a4cda92ad337bb5efecb512643a681b179fa8/Pandoc%20templates/ShunNewPagesLibreOfficeTemplate.odt" }.GetEnumerator() | Where-Object { $_.Value -like "http*" } | ForEach-Object { Invoke-WebRequest -Uri "$($_.Value)?raw=true" -OutFile (Join-Path $d $_.Key) }
```

[You can also download my  whole templates directory here and move them as you see fit, later.](https://github.com/rkingett/writertools/archive/refs/heads/main.zip)

After running the above command, all the templates are in [your Pandoc data directory](https://pandoc.org/MANUAL.html#option--data-dir) so you only need to convert stuff with commands like the below.

[If you make the, templates, folder inside of your Pandoc data directory](https://pandoc.org/MANUAL.html#templates) and put a default.openxml file in that templates directory and rename something, reference.docx, you won't need to specify the template when converting. You could just use a command like this command.

```
pandoc -s Draft.md -o Book.docx
```

To use a particular template in question, reference it directly in your convert command, like the below. The below automatically looks in [your Pandoc data directory](https://pandoc.org/MANUAL.html#option--data-dir)

```
pandoc -s Draft.md --template="$env:APPDATA\pandoc\shunn.openxml" --reference-doc="$env:APPDATA\pandoc\novel.docx" -o Book.docx
```

Otherwise, make the templates yourself below!

## Requirements before making the templates.

The below, though, will definitely take some time to set up. It requires you [knowing Markdown basics,](https://www.markdownguide.org/basic-syntax) being comfortable with using the command line and downloading things from the internet and installing programs, as well as [working with styles and editing styles in Microsoft Word.](https://support.microsoft.com/en-us/office/customize-or-create-new-styles-d38d6e47-f6fc-48eb-a607-1eb120dec563)

[Learn about templates in Pandoc](https://pandoc.org/MANUAL.html#templates)

[Learn about reference files in Pandoc]()

[JAWS tutorials for Microsoft Office are here](https://www.freedomscientific.com/category/webinar/microsoft-office/) and [NVDA tutorials for Word are here](https://www.nvaccess.org/product/microsoft-word-training-for-nvda-ebook/)

[A Microsoft Word Styles tutorial is here](https://support.microsoft.com/en-us/word/customize-or-create-new-styles)

[Getting started with Powershell is a great basic tutorial, enough so you understand what we will be doing below.](https://learn.microsoft.com/en-us/powershell/scripting/learn/ps101/01-getting-started?view=powershell-7.6)

For the command line, we’re going to use PowerShell for this because it’s more versatile.

[If you didn't download these Pandoc templates  above](https://github.com/rkingett/writertools/archive/refs/heads/main.zip) and if you want to do this yourself for the day the provided templates can't be online somewhere anymore, continue reading below to go through making both of these, step by step.

Let’s get started!

## Downloading Pandoc.

[Before we do anything, download Pandoc for your operating system and install it.](https://pandoc.org/installing.html)

[Then, make your Pandoc data directory folder.](https://pandoc.org/MANUAL.html#option--data-dir)

Alternatively, you can run this command in Windows Powershell to install Pandoc and make a data directory folder, something you will need.

```
winget install -e --id JohnMacFarlane.Pandoc --accept-package-agreements --accept-source-agreements; New-Item -Path "$env:APPDATA\pandoc\templates" -ItemType Directory -Force | Out-Null; Set-Location -LiteralPath "$env:APPDATA\pandoc"
```

If you use Chocolatey, the below command will install it for you.

```
choco install pandoc; New-Item -Path "$env:APPDATA\pandoc\templates" -ItemType Directory -Force | Out-Null; Set-Location -LiteralPath "$env:APPDATA\pandoc"
```

After you install Pandoc, restart your computer. Now, you should be good to go.

## Creating your own Shun Manuscript templates.

The below sections will walk you through, step by step, on making your own Shun Manuscript Pandoc reference templates.

[If you don't want to go through the process of making your own Shun reference templates, download all of my templates, here](https://github.com/rkingett/writertools/archive/refs/heads/main.zip) and then [unzip them into your Pandoc data directory](https://pandoc.org/MANUAL.html#option--data-dir)

This method requires a lot of setting up, but it’s going to be worth it in the end. You will only need to set this up once. After you set it up, you can just make copies of your reference document.

[First, make sure your Pandoc data directory is created](https://pandoc.org/MANUAL.html#option--data-dir)

[then, get acquainted with Pandocs commands with this getting started page.](https://pandoc.org/getting-started.html) All commands start with -Pandoc, and are usually one line for this tutorial.

## Pandoc reference files.

The first thing we’re going to need to do is make a reference file for Microsoft Word. When exporting into a Word format, Pandoc references templates so it knows how to style your outputs.

It can’t reference any random template, though. It needs to reference a template based on its structure. This is why we need to make our own template.

## Navigating to make your reference template.

[In order for this to work, we need to make a Pandoc User Data directory folder.](https://pandoc.org/MANUAL.html#option--data-dir) after the Pandoc installation.

Here is a Powershell command that makes a reference document after making a user data directory, the below command will first make a user data directory, then go into the directory, then make a reference file.

```
New-Item -Path "$env:APPDATA" -Name "pandoc" -ItemType Directory; CD CD $env:APPDATA\pandoc; pandoc -o reference.docx --print-default-data-file reference.docx
```

You can also do this step by step below.

### Making a user data directory in Windows, step-by-step GUI version.

Once Pandoc is installed, Open up, Run, by pressing, Windows key plus R.

After the Run dialog opens, put this.

```
%APPDATA%
```

Press enter.

Press, Control, Shift, N, to make a new folder inside of this AppData folder. Call it Pandoc

Now, open up Powershell and the below command will first navigate to your Pandoc directory you just created, then make a reference document, all with one command.

```
CD $env:APPDATA\pandoc; pandoc -o reference.docx --print-default-data-file reference.docx
```

Or, open up Powershell in this user data directory with Windows Explorer.

Press your applications key or Shift F10 on the folder then go down to powershell, then open here as administrator.

Or you can copy as path with the keyboard command, Control+Shift, C, then open up powershell, type, CD, then hit paste.

After opening up powershell above or doing it first then navigate to where your Pandoc user data folder is or any directory where you want to store templates. To navigate to the Pandoc user data folder quickly, you’d do this,

```
CD $env:APPDATA\pandoc
```

CD in command line speak means, change directory. If you have an external hard drive, you’d first enter that external hard drive by typing,

CD DRIVELETTER, where DRIVELETTER is the letter of your actual drive.

If you keep everything on your computer, you need to enter the full path after the, CD, command. For example, to get to the desktop, you could use,

```
CD $home\Desktop
```

Alternatively, you can open up a powershell window at any location from Windows explorer.

To open powershell at any location, navigate to the folder you want to store your templates and manuscripts in. It works best if everything is in one folder, but we’ll worry about that later.

In the address bar, type,

Powershell

And hit enter. No spaces should be between power, and shell.

Now that powershell is open where you want to have it, Let’s make a reference document.

## Generating a generic Pandoc reference document.

To make a reference document, you’d type,

```
pandoc -o reference.docx --print-default-data-file reference.docx
```

To make a LibreOffice reference document,

```
pandoc -o reference.odt --print-default-data-file reference.odt
```

After your reference document is created, open up your reference document in Word or LibreOffice Writer.

## Editing styles in Microsoft Word.

In the past, I had you edit one style at a time, but editing the, normal style, will be the fastest way, leaving us to only change some other things such as changing our heading styles.

[Use this guide to get acquainted with styles and editing styles before continuing.](https://support.microsoft.com/en-us/office/customize-or-create-new-styles-d38d6e47-f6fc-48eb-a607-1eb120dec563) so that the  line spacing is double, first line is indented 0.5 inches, and the font is 12 PT, Times New Roman.

The easiest way to edit the styles with a keyboard is to do the following.

After your reference document is open in word,

1. Press control+alt+shift+s to open the "Styles" pane.
2. Press the up and or down arrow until you find, normal.
3. Press, either, your applications key, if you have one, or, Shift F10. A context menu should open up.
4. Arrow down to, Modify, then press enter.

If your cursor is on a style in the document, control+alt+shift+s to open the "Styles" pane should have you landing on that style in the styles pane.

## Normal style attributes to change.

Once the Modify style dialog box is open, tab to the font ComboBox. Change it to Times New Roman.

Tab to change the size to size 12.

Press, Alt O, to open the format menu. Go down and select, paragraph.

Change the below attributes.

* Font: Times New Roman, 12 pt.
* Alignment: Left-aligned (do not justify Shunn manuscripts).
* Spacing Before: 0 pt.
* Spacing After: 0 pt.
* Line Spacing: Double.
* First Line Indent: 0.5 inches (Set via Alt + S to skip to the special combo box, then arrow down to select, first line. Tab and enter 0.5 in that edit field if it is empty.

Tab to the, okay, button. Press enter. You should land on another okay button. Remember, our modify dialog is still open, so we need to close this one too by pressing enter on, okay.

[After editing the Normal Style,](https://support.microsoft.com/en-us/office/customize-or-create-new-styles-d38d6e47-f6fc-48eb-a607-1eb120dec563) save your edited reference document before we move on to fixing the remaining styles.

## Fixing our heading styles in our reference document.

Because we edited the, normal, style, now we need to fix our headings.

If you didn't close your document, press F6, to navigate to the styles. Arrow up and down until you get to, heading 1.

Press your applications key, or Shift F10, to open the context menu. Arrow down to the modify option and press enter to modify the style the same way we modified the normal style.

### Heading 1 style attributes to change.

* Font. Times new Roman.
* Size. 12.
* Alignment. Centered.
* Spacing Before: 144 pt. This makes the chapter heading start a few inches down from the top, which looks nice.
* Spacing After: 24 pt. This puts a clean break between the heading style and the text body.
* Line spacing. Double.
* Page Break Before: Checked (Found under the Line and Page Breaks tab). To switch tabs, press Control tab.

## Heading level 2 values to change.

* Font. Times new Roman.
* Size. 12.
* Alignment. Centered.
* Space Before: 24 pt (Inserts exactly one blank double-spaced line above the sub-heading).
* Space After: 24 pt (Inserts exactly one blank double-spaced line below the sub-heading).
* Line Spacing: Double.

## Changing the top headers on pages.

Having the page headers nicely done will help out editors and agents that read on electronic devices.

### Step 1: Isolate the First Page Header

Before typing anything, you must tell Word to leave the first page blank.

1. Press Alt + N, then H, then E to open the header area. Your screen reader will announce that you are in the header.
2. Press Alt + J, to open the Header options ribbon menu.
3. Press, A, to enable, different first pages. Your screen reader will say, different first page checkbox checked. If it does not, tab to the checkbox, then check it.
4. Press page down until you hear "header section, page 2, or "Header - Section 1" or "Header page 2"

### Step 2: Set Right Alignment and Add Your Last Name

Shunn format requires the header to sit on the right side of the page.

1. Press Ctrl + R to right-align the paragraph. Your screen reader may say "Align Right" or confirm the change.
2. Type your Last Name followed by a forward slash and a space.

For example

Smith / 

### Step 3: Insert the Automated Title Property

Instead of typing your book title manually, insert a field that updates automatically when you convert from Markdown.

1. Press Alt + N to open the Insert tab.
2. Press Q, then A (or use your screen reader to search for Quick Parts in the Text group).
3. Press Arrow Down to highlight Document Property and press Right Arrow to expand the menu.
4. Arrow down until you hear Title and press Enter.
5. Word inserts a dynamic field block. Press Right Arrow once to move your cursor past this field box.
6. Type a space, a forward slash, and another space. (Your text line now should read: Last Name / [Title Field] / ).

### Step 4: Insert the Automated Page Number Field

Why type page numbers manually when Word can automatically assign them. More than not, people will want page numbers so it is best to add them now.

1. Make sure you inserted a, space, then a, slash, after we inserted our title field.
2. Press Alt + Shift + P. This is the global Microsoft Word shortcut to insert a dynamic page number field instantly at your cursor location.
3. Your screen reader won't say anything but we can review it by pressing the left and right arrow keys. You should hear the current page number (which should be "2").

### Step 5: Verify and Exit

1. Press Up Arrow or Home to read the line with your screen reader. It should read exactly like this: YourLastName / Your Book Title / 2
2. Press Page Up to check the first-page header. Ensure your screen reader says it is completely blank.
3. Press Escape to exit the header view and return to editing your main document template.

## Making a new 'ShunnHeader' style for our contact info and word count.

Shunn requires Contact info to go on the top left, and a rounded word count to go at the top right. Unfortunately, Word cannot round the word count automatically in such a way to where it will convert along with our Markdown files but we can at least make everything look fancy in the meantime, if any publications require this info.

1. Press Control, end, to go to the end of the reference document.
2. Press enter to make a new paragraph.
3. While on that new, blank, paragraph, the Definition style will still be active. Change this to, Normal, style by pressing, Control, Shift, N.
4. Press Ctrl+Alt+Shift+S to open the Styles pane.
5. Tab or shift tab until NVDA announces New Style button, and press Spacebar (or Enter).
6. Type ShunnHeader in the Name field.
7. Tab to Style type and verify it says Paragraph.
8. Tab to Style based on and verify it says Normal (if not, select Normal).
9. Tab to Style for following paragraph and select ShunnHeader (or Normal).
10. Tab to Font and select Times New Roman, then Tab to Font Size and select 12.
11. Press Alt+O, arrow down to Paragraph, and press Enter.
12. Set Alignment to Left, Special indentation to None, Before to 0 pt, After to 0 pt, and Line spacing to Single
13. then press tab until you hear tabs button, then press enter.
14. Type 6.5" in Tab stop position, Tab to Alignment and select Right, keep Leader on 1 (None), press Alt+S to Set, and press Enter to close Tabs.
15. Press Enter to save and close the New Style dialog. Press escape to exit styles, and finally, delete that extra blank line we made.

## Reference Doc Conclusion.

Now be sure to save it! You are done! YAY!

You can name it, reference.docx, if you want Pandoc to use this template by default.

## Shunn Open XML.

Unfortunately, Word's reference documents cannot place things in an exact order by themselves. [To get Pandoc to put our Shunn contact style before our title, and to make sure the word count appears on the right side of our contact info, we need to make an open XML that will do all the aligning for us.](https://pandoc.org/MANUAL.html#templates)

[The Pandoc guide explains templates well](https://pandoc.org/MANUAL.html#templates) but because this can be quite intense, editing wise, I'll show you how to do it all from the Powershell/terminal window.

[If you'd rather skip making the OpenXML yourself, you can download and use mine, here.](https://github.com/rkingett/writertools/blob/1e65de83b1bfae1a6dca7d4265cb327072b25feb/Pandoc%20templates/shunn.openxml)

If you are unable to download the above, the below chained Powershell command makes one for you in your Pandoc Data Directory.

```powershell
$d="$env:APPDATA\pandoc\templates"; New-Item $d -ItemType Directory -Force | Out-Null; $b='<w:body>'+"`n"+'$if(name)$<w:p><w:pPr><w:pStyle w:val="ShunnHeader" /></w:pPr>$name$$if(wordcount)$<w:r><w:tab /></w:r>$wordcount$$endif$</w:p>$endif$'+"`n"+'$if(address1)$<w:p><w:pPr><w:pStyle w:val="ShunnHeader" /></w:pPr>$address1$</w:p>$endif$'+"`n"+'$if(address2)$<w:p><w:pPr><w:pStyle w:val="ShunnHeader" /></w:pPr>$address2$</w:p>$endif$'+"`n"+'$if(phone)$<w:p><w:pPr><w:pStyle w:val="ShunnHeader" /></w:pPr>$phone$</w:p>$endif$'+"`n"+'$if(email)$<w:p><w:pPr><w:pStyle w:val="ShunnHeader" /></w:pPr>$email$</w:p>$endif$'; [IO.File]::WriteAllText("$d\shunn.openxml", ((pandoc -D openxml) -join "`n").Replace('<w:body>', $b))
```

## The YAML to use.

All of the above requires YAML to display all the values and such in the right order.

[You can download and use my YAML data file](https://github.com/rkingett/writertools/blob/1e65de83b1bfae1a6dca7d4265cb327072b25feb/Starting%20Markdown%20files/metadata.yaml) or copy the below to use.

```yaml
---
title: "Novel Title or story title"
author: "by Robert Kingett"
name: "Robert Kingett"
address1: "1234 Writer Universe"
address2: "City, state, Zip"
phone: "555-019-2834"
email: "writer@example.com"
wordcount: "about 85,000 words"
---
```

## Commands to use the templates.

Regardless of which method you picked, [downloading my templates](https://github.com/rkingett/writertools/archive/refs/heads/main.zip) or making your own via styles, now you need to use them.

[If you haven't done so already, make your life a billion times easier by putting all the templates in your Pandoc data directory](https://pandoc.org/MANUAL.html#option--data-dir)

[After the templates are in the Pandoc data directory,](https://pandoc.org/MANUAL.html#option--data-dir) now it's time to use them!

### How to specify reference templates.

If you changed the name of your reference document, you will need to tell Pandoc what reference document to use every time.

We would do this by directing Pandoc to it with this addition.

```
--template="$env:APPDATA\pandoc\shunn.openxml" --reference-doc=ChangeName.docx
```

Since I am on Windows, I always just specify the Pandoc data directory anyway, like this in Powershell.

```
--template="$env:APPDATA\pandoc\shunn.openxml" --reference-doc="$env:APPDATA\pandoc\novel.docx"
```

### Conversion commands.

After you've written something in Markdown, open Powershell.

There's two ways to tell Pandoc what to convert, where to convert. The easiest way is to provide the full input file and output files along with paths.

Let's say you keep everything in your My Documents folder. The below command will tell Pandoc to go into your documents folder and convert the file.

```
pandoc -s "$home/documents/Draft.md" --template="$env:APPDATA\pandoc\shunn.openxml" --reference-doc="$env:APPDATA\pandoc\novel.docx" -o "$home/documents/Book.docx"
```

If you renamed a reference document as, reference.docx, the command doesn't need to tell Pandoc what reference document to use. Pandoc will use the 'reference.docx' template by default.

```
pandoc -s "$home/documents/Draft.md" --template="$env:APPDATA\pandoc\shunn.openxml" -o "$home/documents/Book.docx"
```

But what if you wanted to navigate to the directory first.

We can change directories in Powershell with, CD.

The easiest way is to find your folder, hit Control+Shift, C, to copy the file or folder as a full path, with quotes, ready to paste.

Then, now that path is copied to the clipboard, just type, CD, in Powershell, then hit paste, then enter.

Now we are in your directory, you would use a command like the below because we are already in our desired directory, so no need to specify the full file paths

```
pandoc -s Draft.md --template="$env:APPDATA\pandoc\shunn.openxml" --reference-doc="$env:APPDATA\pandoc\novel.docx" -o Book.docx
```

If you renamed your template file, reference.docx, and your open XML file default.openxml, you don't have to tell Pandoc what reference template to use. We can just use a command like the below, excluding the, reference doc = portion.

```
pandoc -s Draft.md -o Book.docx
``` 

### Merging multiple files into one book with your Shun template.

Before reading the below, make sure that *nothing else* is located in the chapter hub, the place where all your chapter files will go.

The easiest way I’ve found of merging multiple files into one book is to [put your custom reference document in the User data directory](https://pandoc.org/MANUAL.html#option--data-dir) so that Pandoc uses the document every time it converts to Docx.

I like manifests because if you have a lot of folders inside of a chapters folder, as an example, a manifest is the easiest way to keep all of that clean and in order.

I typically have a project folder, and then have characters in 1 folder, chapters in another, and notes in a notes folder inside of that project folder.

The below will make the manifest, taking in a number of factors into account.

```
$u = New-Object System.Text.UTF8Encoding($false); $scan = if (Test-Path -LiteralPath ".\chapters") { ".\chapters" } else { "." }; $disk = @(Get-ChildItem -LiteralPath $scan -Recurse -File | Where-Object { $_.Extension -in '.md', '.txt' -and $_.Name -ne 'manifest.txt' -and $_.Name -notlike '*-Master.md' -and $_.Name -notlike 'readme*' } | Sort-Object { [regex]::Replace($_.DirectoryName, '\d+', { ($args | Select-Object -First 1).Value.PadLeft(5, '0') }) }, { if ($_.BaseName -match '\d') { "0_" + [regex]::Replace($_.Name, '\d+', { ($args | Select-Object -First 1).Value.PadLeft(5, '0') }) } else { "1_" + $_.CreationTimeUtc.Ticks.ToString('D20') + "_" + $_.Name } } | ForEach-Object { $_.FullName -replace ('^' + [regex]::Escape("$PWD\")), '' }); if (Test-Path -LiteralPath ".\manifest.txt") { $kept = @(); $seen = @{}; foreach ($line in @(Get-Content -LiteralPath ".\manifest.txt")) { $trim = $line.Trim(); if (-not $trim) { continue }; $clean = ($trim -replace '^#\s*', '').Trim(); $full = if ([IO.Path]::IsPathRooted($clean)) { $clean } else { Join-Path $PWD $clean }; if (Test-Path -LiteralPath $full) { $rel = (Get-Item -LiteralPath $full).FullName -replace ('^' + [regex]::Escape("$PWD\")), ''; $seen[$rel.ToLower()] = $true; $kept += if ($trim.StartsWith('#')) { "# $rel" } else { $rel } } }; $added = @($disk | Where-Object { -not $seen.ContainsKey($_.ToLower()) }); $final = @($kept + $added); [IO.File]::WriteAllLines("$PWD\manifest.txt", $final, $u); Write-Host "Manifest updated: $($kept.Count) kept in custom order, $($added.Count) new added." } else { [IO.File]::WriteAllLines("$PWD\manifest.txt", $disk, $u); Write-Host "New manifest created with $($disk.Count) file(s)." }
```

Once the Manifest is created, check it, re-order it, fix it, then run the below to build from that manifest.

```
if (-not (Test-Path -LiteralPath ".\manifest.txt")) { Write-Error "No manifest.txt found! Run the Manifest Creator/Updater first."; return }; $files = @(Get-Content -LiteralPath ".\manifest.txt" | Where-Object { $_ -and -not $_.TrimStart().StartsWith('#') } | Where-Object { $p = if ([IO.Path]::IsPathRooted($_)) { $_ } else { Join-Path $PWD $_ }; Test-Path -LiteralPath $p }); if ($files.Count -eq 0) { Write-Error "No valid chapter files found in manifest.txt."; return }; foreach ($f in $files) { $p = if ([IO.Path]::IsPathRooted($f)) { $f } else { Join-Path $PWD $f }; $c = [IO.File]::ReadAllText($p) -replace '(?m)^\\+(#{1,6}\s+)', '$1'; if ($c.Length -gt 0) { [IO.File]::WriteAllText($p, $c.TrimEnd() + "`r`n`r`n") } }; $raw = (pandoc -f markdown $files -t plain | Out-String); $wc = ([regex]::Matches($raw, '\S+')).Count; $rounded = if ($wc -ge 1000) { [int]([Math]::Round($wc / 1000.0, [MidpointRounding]::AwayFromZero) * 1000) } else { [int]([Math]::Round($wc / 100.0, [MidpointRounding]::AwayFromZero) * 100) }; $wcText = 'about {0:N0} words' -f $rounded; $meta = @("-M", "wordcount=$wcText"); if (Test-Path -LiteralPath ".\metadata.yaml") { $mTxt = [IO.File]::ReadAllText("$PWD\metadata.yaml"); if ($mTxt -match '(?m)^wordcount:') { $mTxt = [regex]::Replace($mTxt, '(?m)^wordcount:.*$', "wordcount: `"$wcText`""); [IO.File]::WriteAllText("$PWD\metadata.yaml", $mTxt) }; $meta = @("--metadata-file=metadata.yaml", "-M", "wordcount=$wcText") }; $tpl = @(); if (Test-Path "$env:APPDATA\pandoc\shunn.openxml") { $tpl += "--template=$env:APPDATA\pandoc\shunn.openxml" }; if (Test-Path "$env:APPDATA\pandoc\novel.docx") { $tpl += "--reference-doc=$env:APPDATA\pandoc\novel.docx" }; pandoc -s -f markdown @meta $files @tpl -o "$((Get-Item -LiteralPath $PWD).Name).docx"; [System.Media.SystemSounds]::Beep.Play()
```

And the below will check for all files in a Chapters folder, make the manifest, then compile based off that manifest.

```
$u = New-Object System.Text.UTF8Encoding($false); if ((Test-Path -LiteralPath ".\chapters") -or -not (Test-Path -LiteralPath ".\manifest.txt")) { $scan = if (Test-Path -LiteralPath ".\chapters") { ".\chapters" } else { "." }; $lines = @(Get-ChildItem -LiteralPath $scan -Recurse -File | Where-Object { $_.Extension -in '.md', '.txt' -and $_.Name -ne 'manifest.txt' -and $_.Name -notlike '*-Master.md' -and $_.Name -notlike 'readme*' } | Sort-Object { [regex]::Replace($_.DirectoryName, '\d+', { $args[0].Value.PadLeft(5, '0') }) }, { [regex]::Replace($_.Name, '\d+', { $args[0].Value.PadLeft(5, '0') }) } | ForEach-Object { $_.FullName -replace ('^' + [regex]::Escape("$PWD\")), '' }); [IO.File]::WriteAllLines("$PWD\manifest.txt", $lines, $u) }; $files = @(Get-Content -LiteralPath ".\manifest.txt" | Where-Object { $_ -and -not $_.StartsWith('#') }); foreach ($f in $files) { $p = if ([IO.Path]::IsPathRooted($f)) { $f } else { Join-Path $PWD $f }; $c = [IO.File]::ReadAllText($p) -replace '(?m)^\\+(#{1,6}\s+)', '$1'; if ($c.Length -gt 0) { [IO.File]::WriteAllText($p, $c.TrimEnd() + "`r`n`r`n") } }; $raw = (pandoc -f markdown $files -t plain | Out-String); $wc = ([regex]::Matches($raw, '\S+')).Count; $rounded = if ($wc -ge 1000) { [int]([Math]::Round($wc / 1000.0, [MidpointRounding]::AwayFromZero) * 1000) } else { [int]([Math]::Round($wc / 100.0, [MidpointRounding]::AwayFromZero) * 100) }; $wcText = 'about {0:N0} words' -f $rounded; $meta = @("-M", "wordcount=$wcText"); if (Test-Path -LiteralPath ".\metadata.yaml") { $mTxt = [IO.File]::ReadAllText("$PWD\metadata.yaml"); if ($mTxt -match '(?m)^wordcount:') { $mTxt = [regex]::Replace($mTxt, '(?m)^wordcount:.*$', "wordcount: `"$wcText`""); [IO.File]::WriteAllText("$PWD\metadata.yaml", $mTxt) }; $meta = @("--metadata-file=metadata.yaml", "-M", "wordcount=$wcText") }; $tpl = @(); if (Test-Path "$env:APPDATA\pandoc\shunn.openxml") { $tpl += "--template=$env:APPDATA\pandoc\shunn.openxml" }; if (Test-Path "$env:APPDATA\pandoc\novel.docx") { $tpl += "--reference-doc=$env:APPDATA\pandoc\novel.docx" }; pandoc -s -f markdown @meta $files @tpl -o "$((Get-Item -LiteralPath $PWD).Name).docx"; [System.Media.SystemSounds]::Beep.Play()
```


## Other resources.

* [You can also find other Shun Manuscript templates on this website](https://pandoc-templates.org/)
* [This other tutorial has reference files for LibreOffice](https://www.autodidacts.io/convert-markdown-to-standard-manuscript-format-odts-docs-and-pdfs-with-pandoc/)

I hope this helped someone! It can take a lot to set up, but when you do get it set up, you can just write in plain text, and convert it to a beautiful, formatted, document in seconds!

# Extra tutorials and optional enhancements.

## Editing styles in LibreOffice Writer.

I am a Word user more than a LibreOffice user but the below should be a decent guide on editing the style in the reference document.

To edit your [LibreOffice styles for writer,](https://help.libreoffice.org/6.2/en-US/text/swriter/01/05130000.html?&DbPAR=WRITER&System=WIN) do the following with the keyboard.

[Learn about styles in Writer here.](https://help.libreoffice.org/6.2/en-US/text/swriter/01/05130000.html?&DbPAR=WRITER&System=WIN) the important style types are the paragraph styles.

After your ODT reference file is created, open the reference file in LibreOffice Writer.

Press, Alt, P, Papa, to open the edit style dialog box.

At the top, you should see tabs. Pressing Control Tab to cycle through these should work but if it doesn’t work for you, shift tab until your screen reader focus lands on the tab row at the top.

Switch to the, indents and spacing, tab.

tab until you hear, `First line: 0.00″`

Change the numeral to 0.50. It should now say, `First line: 0.50″`

Tab until you hear, line spacing option pane ComboBox. Change it to double.

Apply the changes, and then save your reference document.

The font style and font size are already where they should be, but if you wanted to edit other styles to match your newly edited style, you can edit all styles by pressing F11.

If editing other styles, I’d change the, first line, style to match the edited paragraph style. If you don’t want to edit other styles, you can save the reference document and close LibreOffice.

## Creating new Chapter files.

I often times split longer projects up into separate files. I am a lazy person though so I always have the computer make me a batch of files at one time.

```
1..10 | ForEach-Object { New-Item ('Chapter{0:D2}.md' -f $_) }
```

## Converting multiple DOCX files into Markdown.

Just in case you wanted to convert any directory of Docx files to Markdown, and the order doesn’t matter, use the below command after navigating to the directory containing the files in power shell.

```
gci -r -i *.docx |foreach{$md=$_.directoryname+"\"+$_.basename+".md";pandoc -f docx --wrap=none -s $_.name -o $md}
```

The above will make Markdown versions of your Docx files. It won’t merge all of them though, only make an MD version of your Docx files in the folder.

## Using prosegrinder's scripts on Windows.

[This directory of prosegrinder's scripts does some extra things, such as splitting chapters and otherwise.](https://github.com/prosegrinder/pandoc-templates)

[First, download the latest zipped script directory from this page.](https://github.com/prosegrinder/pandoc-templates/archive/refs/heads/main.zip)

Extract the folder to a folder where you’ll remember it.

Open up powershell and then navigate to this folder, the unzipped script folder.

Alternatively, you can navigate there using Windows Explorer. Navigate to the folder and then type, powershell, in the address bar.

Inside this folder, you can change the test folder to work, or BookDraft, all one word, or anything you want. The simplest thing to do is just use the test folder to store your manuscripts and short stories.

Inside the test folder, you’ll find a short folder and long folder.

Go into each folder, open up each first MD file in notepad, and edit the YAML data at the top. You’ll only need to do this once. Change all contact information to your own contact information.

After you change your contact information and delete the sample text below the YAML data, save the documents and then close the files after deleting all the sample text below the YAML data.

Now, all you need is the below commands. You can even split your book up into separate documents and merge them all with one command.

All of the below commands will output your output files to your desktop.

To convert single files, you’d use the command below, making sure to tell Pandoc where your manuscript file is.

If you wrote everything in one long file, use the below command, replacing name’s as needed.

```
.\bin\md2short.ps1 -overwrite -modern -output $env:USERPROFILE/Desktop/Book.docx './test/long/Book.md'
```

If you created a short story, use the below command, replacing name’s as needed.

```
.\bin\md2short.ps1 -overwrite -modern -output $env:USERPROFILE/Desktop/ShortStory.docx './test/short/story.md'
```

With this script, you can merge all files in a folder in order. When saving files to a folder, or renaming files, make sure to save the files with sequential numbers. Like this,

0010 intro.

0020 Start.

0030 END.

The important thing is to have the numbers at the beginning the same length, and make sure they are in sequential order.

For longer projects with multiple chapters, after all chapters have name’s in sequential order, use the below code.

```
.\bin\md2long.ps1 -overwrite -modern -output $env:USERPROFILE/Desktop/Book.docx './test/long/*.md'
```

## Convert DOCX to Markdown.

If you wanted to convert a file to plain text and or markdown, use the below command. Even if you type Markdown syntax into a plain text file without the MD extension, Pandoc will still convert it correctly later.

```
pandoc -s draft.docx --output draft.md --wrap=none
```

## Working with track changes in plain text.

There might be cases where you need to work with track changes but you want track changes to work in your text editor.

[I explain in greater detail about this in my plain text workflow explanation](/posts/6121) but if you just want some commands to use, use the below.

```
pandoc -s draft.docx --output draft.md --wrap=none --track-changes=all
```

The above command prints all suggestions and comments, but does not accept or reject anything.

If I want to accept everything and just read the changed output as plain text, I use,

``
`pandoc -s draft.docx --output draft.md --wrap=none --track-changes=accept
```

The above accept command doesn’t include comments in the output so if I want to read comments as plain text but exclude all the suggestions, I accept all suggested changes in Microsoft Word by pressing, accept all and stop tracking, in the document. I then save and close the document. With Pandoc, I then put,

```
pandoc -s draft.docx --output draft.md --wrap=none --track-changes=all
```

## The end. Donation?

[If you found this guide helpful, consider tossing some money my way](/tips)