# XSS

## Never Insert Untrusted Data

`<!--...NEVER PUT UNTRUSTED DATA HERE...-->` inside an HTML comment
 
`<div ...NEVER PUT UNTRUSTED DATA HERE...=test />` in an attribute name
 
`<NEVER PUT UNTRUSTED DATA HERE... href="/test" />` in a tag name

## [Context] Escape Before Inserting Untrusted Data
### Use the OWASP Java Encoder

The general pattern is to utilize the OWASP Java Encoder in user interface code and wrap all variables added dynamically to HTML with a proper encoding function. The encoding pattern is "e:forContextName(untrustedData)", where "ContextName" is the name of the target context and "untrustedData" is untrusted output.

#### Basic HTML Context
```jsp
 <body>${Encode.forHtml(UNTRUSTED)}</body>
``` 

#### HTML Content Context
```jsp
 <textarea name="text">${e:forHtmlContent(UNTRUSTED)}</textarea>
``` 

#### HTML Attribute context
```jsp
 <input type="text" name="address" value=${e:forHtmlAttribute(UNTRUSTED)}" />
```
Generally e:forHtml(UNTRUSTED) is also safe but slightly less efficient for the above two contexts (for textarea content and input value text) since it encodes more characters than necessary but might be easier for developers to use.


#### Javascript Block context
```jsp
  <script type="text/javascript">
      var msg = "${e:forJavaScriptBlock(UNTRUSTED)}";
      alert(msg);
  </script>
```

#### Javascript Variable context
```jsp
  <button onclick="alert('${e:forJavaScriptAttribute(UNTRUSTED)}');">
      click me
  </button>
 ```
JavaScript Content Notes: e:forJavaScript(UNTRUSTED) is safe for the above two contexts, but encodes more characters and is less efficient.

#### CSS contexts
```jsp
 <div style="width:${e:forCssString(UNTRUSTED)}">
 <div style="background:${e:forCssUrl(UNTRUSTED)}">
```

#### Encode URL parameter values
```jsp
 <a href="/search?value=${e:forUriComponent(UNTRUSTED)}&order=1#top">
```

#### Encode REST URL parameters
```jsp
 <a href="/page/${e:forUriComponent(UNTRUSTED)}">
```

#### Full Untrusted URL
```jsp
  <a href="${e:forHtmlAttribute(untrustedUrl)}">
  	${e:forHtmlContent(untrustedLinkName)}
  </a>
```
 Note the linkable text needs to be encoded in a different context.
  
### JSTL Attribute context

Don't use encoding function in JSTL Tags attributes.

```jsp
<table>
    <c:forEach var="book" items="${books}">
        <tr>
            <td>${e:forHtml(book.title)}</td>
            <td>${e:forHtml(book.author)}</td>
            <td>${e:forHtml(book.isbn)}</td>
        </tr> 
    </c:forEach>
</table>
```

```jsp
<c:choose>
	<c:when test="${IsExternalTab}">
		<c:set var="gridTab" value="${UNTRUSTED}" />
		<c:set var="CallerModuleName" value="${UNTRUSTED}" />
	</c:when> 
	<c:otherwise>
		<c:set var="gridTab" value="${UNTRUSTED}" />
		<c:set var="CallerModuleName" value="${UNTRUSTED}" />
	</c:otherwise>
</c:choose>

<script type="text/javascript">
    var gridTab = '${e:forJavaScript(gridTab)}';
    var callerModuleName = "${e:forJavaScript(CallerModuleName)}";
</script>
```

### PS Tags Attribute context

Don't use encoding function in PS (Program Scope) Tags attributes.

```diff
+ <ps:loadingDiv name="filterFormLoading${gridIdx}" />
- <ps:loadingDiv name="filterFormLoading${e:forHtml(gridIdx)}" />
```

### Old encoders
Don't use old encoding functions such as ps:escapeHtml, ps:unescapeHtml, ps:escapeJs, ps:unescapeJs.

```diff
+ <input type="hidden" name="impSpecId" id="impSpecId" value="${e:forHtml(impSpecId)}">
- <input type="hidden" name="impSpecId" id="impSpecId" value="${ps:escapeHtml(impSpecId)}">
```

## References

* https://github.com/OWASP/owasp-java-encoder/wiki/2)-Use-the-OWASP-Java-Encoder
* https://www.owasp.org/index.php/XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet#RULE_.230_-_Never_Insert_Untrusted_Data_Except_in_Allowed_Locations
* https://www.owasp.org/index.php/JSP_JSTL
* https://www.owasp.org/index.php/J2EE_Bad_Practices:_JSP_Expressions
* https://www.owasp.org/index.php/XSS_Experimental_Minimal_Encoding_Rules
* http://www.umsl.edu/~siegelj/CS4010/JSP/Chapter9slides.pdf
* https://coderanch.com/t/528521/java/Passing-JSTL-variable-special-characters
* https://www.checkmarx.com/2017/10/09/3-ways-prevent-xss/