### Small status descriptors for UI elements  
   
> The Material Design Lite (MDL) badge component is an onscreen notification element. A badge consists of a small circle, typically containing a number or other characters, that appears in proximity to another object. A badge can be both a notifier that there are additional items associated with an object and an indicator of how many items there are [...](https://getmdl.io/components/index.html#badges-section)


A badge inside a link.

    <js:A text="This link contains a badge." href="http://flex.apache.org">
        <js:beads>
            <mdl:Badge dataBadge="1"/>
        </js:beads>
    </js:A>


A badge inside a link with no badge background color.

    <js:A text="This badge has no background color." href="http://flex.apache.org">
        <js:beads>
           <mdl:Badge dataBadge="5" noBackground="true"/>
        </js:beads>
    </js:A>