Welcome to the CypressDemo wiki!

Folder Structure

`something`

--e2e(main)___Test__
	            |__spec.cy.js

--fixture__
           |__demo_data.json
       
--node_modules

--object_repository___
                      |__assertion
                      |           |__actions.js
                      |           |__mouse_actions.js
                      |           |__verifications.js
                      |           |__viewport.js
                      |
                      |__locators
                      |          |__demo_locator.js
                      |
                      |__moduleFunctions__
                                          |__demo_module.js
     
--report
--screenshots__demo_spec.png
--test-results
--support___
            |__command.js
            |__e2e.js

--cypress.config.js
--package-lock.json
--package.json
