xml version="1.0"?>
<flowgorithm fileversion="4.2">
    <attributes>
        <attribute name="name" value="1-misol"/>
        <attribute name="authors" value="user"/>
        <attribute name="about" value=""/>
        <attribute name="saved" value="2026-12-01 02:46:21 "/>
        <attribute name="created" value="dXNlcjtXSU4tSEhIUlBOQ1E2NEM7MjAyNi0xMi0wMTsiMDI6MzE6NTEgIjsyNjg4"/>
        <attribute name="edited" value="dXNlcjtXSU4tSEhIUlBOQ1E2NEM7MjAyNi0xMi0wMTsiMDI6NDY6MjEgIjsxOzI3OTk="/>
    </attributes>
    <function name="Main" type="None" variable="">
        <parameters/>
        <body>
            <declare name="username, usernameInput, password, passwordInput" type="String" array="False" size=""/>
            <assign variable="username" expression="&quot;admin&quot;"/>
            <assign variable="password" expression="&quot;1&quot;"/>
            <input variable="usernameInput"/>
            <input variable="passwordInput"/>
            <if expression="username == usernameInput and password == passwordInput">
                <then>
                    <output expression="&quot;Dasturga xush kelibsiz&quot;" newline="True"/>
                </then>
                <else>
                    <output expression="&quot;Username yoki password xato&quot;" newline="True"/>
                </else>
            </if>
        </body>
    </function>
</flowgorithm>
