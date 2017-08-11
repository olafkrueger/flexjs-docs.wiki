The [origin version](https://docs.google.com/document/d/1pW599xo-Icys-xXEeNi6tbTcH-iMepbTR6WcviLy7i8/edit#heading=h.spr36tpnpjy1) of this document was written by Gale Harbs.
Thanks for contributing this awesome stuff!

# Introduction

I needed a tabbed interface for an app and FlexJS does not yet have a built-in component which does this. I searched for some nicely formatted tabbed UIs and I found one I liked. If you open the project, you will see there’s a specific hierarchy of HTML, CSS and JS that’s all needed for it to work correctly. I thought this would be a great opportunity to explain how to incorporate something like this into a project.

# Step 1: Understanding the Structure
I stripped the content down to its core. This left me with the following HTML structure:

    <section class="wrapper">
        <ul class="tabs">
            <li class="active">Item 1</li>
            <li>Item 2</li>
            <li>Item 3</li>
        </ul>
        <ul class="tab__content">
            <li class="active">
                <div class="content__wrapper">
                    <h2>Section 1</h2>
                    <p>Section 1 text</p>
                </div>
            </li>
            <li>
                <div class="content__wrapper">
                    <h2>Section 2</h2>
                    <p>Section 2 text</p>
                </div>
            </li>
            <li>
                <div class="content__wrapper">
                    <h2>Section 3</h2>
                    <p>Section 3 text</p>
                </div>
            </li>
        </ul>
    </section>

The significant part of this is that we need the following pieces:
* A  “wrapper” around everything
* A `<ul>` element for the tabs
* A `<ul>` element for the content
* A `<li>` element for each of the tabs
* A `<ul>` element for each of the content sections.

