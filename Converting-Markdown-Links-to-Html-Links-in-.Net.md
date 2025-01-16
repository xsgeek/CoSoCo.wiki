# Markdown links to html links in C#

## Final C# code solution

``` c#
using System;
using System.Text.RegularExpressions;

class Program
{
   static void Main()
   {
       string markdownLink = "[OpenAI](https://www.openai.com)";
       string htmlLink = ConvertMarkdownLinkToHtml(markdownLink);
       Console.WriteLine(htmlLink);
   }

   static string ConvertMarkdownLinksToHtml( string markdownBlock )
   {
      string pattern = @"\[(?<text>[^\]]+)\]\((?<url>[^)]+)\)";

      // Replace Markdown links with HTML links
      string htmlBlock = Regex.Replace( markdownBlock , pattern , "<a href=\"${url}\">${text}</a>" );
      return htmlBlock;
   }
}
```

### Input
`Footnote / disclaimer with markdown links like [Offering Circular](https://example.com/) and [Risks related to this offering](https://example.com/)`

### Output
`Footnote / disclaimer with markdown links like <a href="https://example.com/">Offering Circular</a> and <a href="https://example.com/">Risks related to this offering</a>`

## Simple case of converting a single known Markdown link to Html

Here is a simple example of how you can convert a Markdown link to an HTML link in .NET using C#:

``` c#
using System;
using System.Text.RegularExpressions;

class Program
{
    static void Main()
    {
        string markdownLink = "[OpenAI](https://www.openai.com)";
        string htmlLink = ConvertMarkdownLinkToHtml(markdownLink);
        Console.WriteLine(htmlLink);
    }

    static string ConvertMarkdownLinkToHtml(string markdownLink)
    {
        // Regular expression to match Markdown link syntax
        string pattern = @"\[(.*?)\]\((.*?)\)";
        string replacement = "<a href=\"$2\">$1</a>";

        // Replace Markdown link with HTML link
        string htmlLink = Regex.Replace(markdownLink, pattern, replacement);
        return htmlLink;
    }
}
```

Explanation:
Regex Pattern: The pattern `\[(.*?)\]\((.*?)\)` is used to match the Markdown link syntax.
`\[(.*?)\]` captures the link text.
`\((.*?)\)` captures the URL.
Replacement: The replacement string `<a href=\"$2\">$1</a>` constructs the HTML link using the captured groups.

This code will convert a Markdown link like `[OpenAI](https://www.openai.com)` to an HTML link like `<a href="https://www.openai.com">OpenAI</a>`.

## Bit more complex extracting out all the Markdown links in an arbitrary markdown block.

> Given the following Markdown, what RegEx expression would find all the markdown links in the text? Footnote / disclaimer with markdown links like [Offering Circular](https://example.com/) and [Risks related to this offering](https://example.com/)

To find all Markdown links in the text, you can use the following regular expression:

``` regex
\[[^\]]+\]\([^)]+\)
```

Explanation:
- `\[ matches the opening square bracket [.`
- `[^\]]+ matches any characters except ] (the link text).`
- `\] matches the closing square bracket ].`
- `\( matches the opening parenthesis (.`
- `[^)]+ matches any characters except ) (the URL or link target).`
- `\) matches the closing parenthesis ).`

##### Example:

Given your text:

``` less
Footnote / disclaimer with markdown links like [Offering Circular](https://example.com/) and [Risks related to this offering](https://example.com/)
```

The matches will be:

1. `[Offering Circular](https://example.com/)`
1. `[Risks related to this offering](https://example.com/)`


