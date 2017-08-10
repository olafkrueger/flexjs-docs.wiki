### Small status descriptors for UI elements  

Origin MDL introduction at [https://getmdl.io/components/index.html#badges-section](https://getmdl.io/components/index.html#badges-section)
<br><br><br>
A badge inside a link.

    <js:A text="This link contains a badge." href="http://flex.apache.org">
        <js:beads>
            <mdl:Badge dataBadge="1"/>
        </js:beads>
    </js:A>
<br><br>
A badge inside a link with no badge background color.

    <js:A text="This badge has no background color." href="http://flex.apache.org">
        <js:beads>
           <mdl:Badge dataBadge="5" noBackground="true"/>
        </js:beads>
    </js:A>