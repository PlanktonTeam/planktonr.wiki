Welcome to the planktonr wiki!

## Notes on creation of the package.

`create_package()`    
`use_git()`    
`use_r()`    
`load_all()`    
`check()`    
`document()`    
`use_*_licence()`    

## Tips while writing package
`devtools::document()`    
`pkgload::load_all()`    
`devtools::check()`    
`devtools::build_readme()`    

`usethis::use_vignette("my-vignette")` # To create your first vignette    
`usethis::use_pkgdown()` # Run once to configure your package to use pkgdown    

`use_lifecycle_badge("Experimental")`    
`usethis::use_github_action_check_standard()`    
`usethis::use_coverage(type = c("codecov"))`   
`devtools::build_readme()` # Update the readme    
`pkgdown::build_site()` # Use pkgdown to update your website    
