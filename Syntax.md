# Syntax. Juicy.
Like any programming language, everything has a specific syntax, or rules you need to follow when working with YAML. This page will (hopefully) teach you all about the syntax you need to know to be able to use good YAML practice like it's second nature.
Firstly, we'll be starting off with a few basic rules for working with YAML. After that, we'll be moving onto variable syntax, so that you can properly declare your variables.

### Indentation
Like most, if not all programming languages, indentation is very important. When copying and pasting, this is something most people will also overlook, so it's always best you manually type everything or just ensure you check your entire file over once you finish the file.
When indenting, I like to follow something called the "two-tap" rule. It goes like this: "The deeper you go into a section, indent by two". Since YAML doesn't like the TAB key, you'll have to use the spacebar key for your indentation. This might sound annoying, but it won't be so bad, as long as you remember that **YAML sections and keys should always be indented by a multiple of two.** This sounds confusing at first, but, hopefully with a visual example, it won't be so bad. Take a look:
    
    section: #This is a section, this won't be indented, as you don't need to indent for NEW sections. Think of these as parents.
      key: 50 #This is a key, this was "two-tapped" indented in, as it is a part of this section. Think of this as the child.
      section2: #This is a section inside a section, this was "two-tapped" in from the parent section, as it is still part of the original section.
        key2: 'Hello there!' #This is a key, this was "two-tapped" in from its parent section, which is section2. Section2 is a child of section.
    newSection: #This was not two-tapped into section, as it is an entirely new section. This does not need to be a child of anything.
      newKey: 'E' #This was two-tapped into newSection, as it needs to be a child of newSection. Without this indentation, YAML wouldn't know that this was a part of newSection. You would also see a YAML error.

In this code, do you see where I've needed to use certain sections keys, I've indented those keys into the section it's in? I've also made a section inside a section for you to look at, to show you how the "two-tap" rule would properly apply. Indentation like this is very important in YAML. It can make or break your configurations and can be very hard to find in larger, chunkier files.

### Variable Syntax
Variable what now? That's right, variables also have syntax. As you've seen in previous lessons, keys, or more specifically, their values, have certain syntax, or rules you need to follow when declaring them. In case you didn't know, declaring a variable essentially means you're telling YAML that your value is a variable of a certain type, this is important to learn, as you don't want to confuse a String for an Integer. That, in theory, would cause an error. Since there are different variable types, and each one has a different syntax, I'll be separating each one into a separate explanation.
