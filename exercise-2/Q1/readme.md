Defferent between Html and JSX Syntax
+ HTML
    -Uses class attribute to add CSS classes
    -Uses for attribute in <label>
    -Some tags can be written without closing (like <img> or <input>)
    -Cannot directly use JavaScript inside HTML
    -Event attributes are lowercase like onclick
    -Attribute names are mostly lowercase
    -HTML is interpreted by the browser

-JSX
    -Uses className because class is a reserved word in JavaScript
    -Uses htmlFor because for is a reserved word in JavaScript
    -All tags must be properly closed (like <img /> or <input />).
    -Can write JavaScript expressions inside {}
    -Event handlers use camelCase like onClick
    -Many attributes use camelCase (e.g., tabIndex, onChange)
    -JSX is compiled into JavaScript (React.createElement) before running in the browser