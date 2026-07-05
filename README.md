 # Font Spy Community                                                                                                                   
                                                                                                                                           
    Welcome to the official community hub for **Font Spy** by **Binary Boots**.                                                            
                                                                                                                                           
    > ⚠️ This repository is not for source code.                                                                                           
    > It is dedicated to support, feedback, bug reports, feature requests, and community discussions for a premium macOS application.      
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Quick Access                                                                                                                        
                                                                                                                                           
    * 💬 **Start a Discussion**                                                                                                            
      Questions, ideas, feedback, workflow suggestions, and general product discussion                                                     
      https://github.com/Binary-Boots/Font-Spy-Community/discussions                                                                       
                                                                                                                                           
    * 🐞 **Report a Bug / Submit an Issue**                                                                                                
      Reproducible problems, defects, and structured feature requests                                                                      
      https://github.com/Binary-Boots/Font-Spy-Community/issues                                                                            
                                                                                                                                           
    * 🛒 **View on the Mac App Store**                                                                                                     
      https://apps.apple.com/us/app/font-spy/id6759612223?mt=12                                                                            
                                                                                                                                           
    * ⭐ **Write a Review**                                                                                                                
      https://apps.apple.com/app/id6759612223?action=write-review                                                                          
                                                                                                                                           
    * 📄 **Product Page**                                                                                                                  
      https://binaryboots.com/products/font-spy.html                                                                                       
                                                                                                                                           
    * 🌐 **Official Website**                                                                                                              
      https://binaryboots.com/                                                                                                             
                                                                                                                                           
    * ✉️ **Contact**                                                                                                                       
      [contact@binaryboots.com](mailto:contact@binaryboots.com)                                                                            
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## About Font Spy                                                                                                                      
                                                                                                                                           
    **Font Spy** is a native macOS utility built using SwiftUI for auditing font dependencies inside **Apple Motion** and **Final Cut Pro**
  template libraries.                                                                                                                      
                                                                                                                                           
    It helps editors, motion designers, template creators, and production teams discover which fonts are used inside Motion template files 
  before missing-font warnings slow down delivery.                                                                                         
                                                                                                                                           
    Font Spy scans template folders, indexes font references, compares detections against installed system fonts, highlights missing       
  references, and exports clean reports for handoffs, archives, and reviews.                                                               
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Key Capabilities                                                                                                                    
                                                                                                                                           
    * 🔎 **Deep Multi-Threaded Scanning**                                                                                                  
      Scan Apple Motion and Final Cut Pro template folders using optimized, concurrent background threads (configurable from 1 to 16       
  parallel threads) that parse files quickly without locking the macOS user interface.                                                     
                                                                                                                                           
    * 🎬 **Built for Motion Template Files**                                                                                               
      Fully parses `.moti` (Titles), `.motr` (Transitions), `.motn` (Generators), and `.moef` (Effects) template files.                    
                                                                                                                                           
    * 🧠 **Three-Tier System Font Matching**                                                                                               
      Thread-safely compares detected fonts against macOS system libraries using a progressive verification pipeline:                      
      1. *Exact Match*: Compares PostScript names, display names, and font families.                                                       
      2. *Suffix-Stripping Fallback*: Automatically strips standard weight/style suffixes (e.g., `-Regular`, `-Bold`, `-Italic`, `-Light`, 
  `-Medium`, `-Black`, `-Thin`) to match base families.                                                                                    
      3. *Partial Containment Fallback*: Identifies and suggests matching font groups for manual confirmation.                             
                                                                                                                                           
    * ⬇️ **Individual & Batch System Font Downloads**                                                                                      
      When missing fonts are available on Apple’s system servers, download them individually or trigger a single-click batch download of   
  all missing fonts simultaneously, complete with real-time download progress tracking.                                                    
                                                                                                                                           
    * 🔗 **Quick-Access External Resources**                                                                                               
      When required fonts aren't natively hosted on Apple's system servers, look them up instantly using built-in shortcuts to Google Fonts,
  Adobe Fonts, Font Squirrel, and DaFont.                                                                                                  
                                                                                                                                           
    * 📊 **Dashboard & Data Insights**                                                                                                     
      Review high-level metrics of processed files, unique fonts, and file types. Visualizes distribution percentages using responsive     
  sector (donut) charts and showcases top typography dependencies using bar charts.                                                        
                                                                                                                                           
    * ⚡ **FTS5-Powered Search & SQLite Cache**                                                                                            
      Stores and caches analysis results in a local SQLite database using Write-Ahead Logging (WAL), page-size tuning, and memory-mapped IO
  (256MB mmap). Queries run against SQLite's virtual FTS5 engine using the Porter stemming tokenizer for instant, debounced (300ms) search 
  results.                                                                                                                                 
                                                                                                                                           
    * 🌐 **Dynamic Multilingual Support (48 Languages)**                                                                                   
      Change the interface language on-the-fly via runtime localization bundle swizzling. Fully supports **48 localized languages**        
  (including English, Spanish, French, German, Arabic, Simplified Chinese, Hindi, Urdu, Japanese, Russian, Korean, Portuguese, and many    
  others) without requiring an app restart.                                                                                                
                                                                                                                                           
    * ⌨️ **Comprehensive Keyboard Navigation**                                                                                             
      Optimized keyboard shortcut support featuring an in-app cheatsheet panel (`⌘ + /`) and shortcuts for directory selection (`⌘ + O`),  
  starting/canceling searches (`⌘ + Return`), exporting (`⌘ + E`), clearing search (`⌘ + K`), preferences (`⌘ + ,`), theme toggle (`⌘ + T`),
  and swift tab switching (`⌘ + 1` through `⌘ + 4`).                                                                                       
                                                                                                                                           
    * ♿ **Pro Accessibility Settings**                                                                                                    
      Deep integration with system accessibility guidelines via a dedicated panel (`⌘ + ⌥ + A`) offering custom text size scaling (1.0 to  
  3.0 scale supporting Dynamic Type sizes up to `.accessibility5`), high-contrast borders and backdrops, manual force dark theme override, 
  and a "differentiate without color" option.                                                                                              
                                                                                                                                           
    * 🔒 **Private & Sandbox-Secure**                                                                                                      
      Font analysis stays local on your Mac. Font Spy is sandboxed and uses Apple's Security-Scoped Bookmarks (`selectedDirectoryBookmark`)
  to securely remember user-selected folder permissions across app launches.                                                               
                                                                                                                                           
    * 📤 **Exportable Reports**                                                                                                            
      Export raw file-by-file results or summarized font reports as clean, shareable CSV or JSON files.                                    
                                                                                                                                           
    * 🌗 **Native Light & Dark Mode**                                                                                                      
      Seamlessly styled to feel native on macOS in both light and dark appearances, supporting system synchronization or manual overrides. 
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Supported Template Types                                                                                                            
                                                                                                                                           
    Font Spy focuses on Apple Motion and Final Cut Pro template files that commonly contain font references:                               
                                                                                                                                           
    | File Type | Template Category | Purpose                                                   |                                          
    | --------- | ----------------- | --------------------------------------------------------- |                                          
    | `.moti`   | Titles            | Audit title templates before packaging or installation    |                                          
    | `.motr`   | Transitions       | Check transition packs for hidden typography requirements |                                          
    | `.motn`   | Generators        | Find generator font dependencies without opening Motion   |                                          
    | `.moef`   | Effects           | Spot fonts used inside effects and plugin templates       |                                          
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Common Use Cases                                                                                                                    
                                                                                                                                           
    Font Spy is useful when you need to:                                                                                                   
                                                                                                                                           
    * Prepare a Final Cut Pro template pack for delivery                                                                                   
    * Audit client Motion templates before handoff                                                                                         
    * Find missing fonts before opening a project                                                                                          
    * Confirm which fonts are required across a template library                                                                           
    * Export a clean font dependency report for clients or teammates                                                                       
    * Review typography usage across large folders of Motion assets                                                                        
    * Avoid surprise missing-font warnings during editing, packaging, or installation                                                      
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## How to Use This Repository                                                                                                          
                                                                                                                                           
    ### Discussions — Primary Community Channel                                                                                            
                                                                                                                                           
    Use **Discussions** for:                                                                                                               
                                                                                                                                           
    * Product questions                                                                                                                    
    * Workflow ideas                                                                                                                       
    * Feature suggestions                                                                                                                  
    * Feedback about the app experience                                                                                                    
    * Requests for improvements                                                                                                            
    * Questions about Apple Motion or Final Cut Pro font audit workflows                                                                   
                                                                                                                                           
    https://github.com/Binary-Boots/Font-Spy-Community/discussions                                                                         
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ### Issues — Bugs & Structured Requests                                                                                                
                                                                                                                                           
    Use **Issues** for:                                                                                                                    
                                                                                                                                           
    * Bug reports                                                                                                                          
    * Reproducible problems                                                                                                                
    * App crashes                                                                                                                          
    * Incorrect font detection                                                                                                             
    * Export issues                                                                                                                        
    * Structured feature requests                                                                                                          
                                                                                                                                           
    https://github.com/Binary-Boots/Font-Spy-Community/issues                                                                              
                                                                                                                                           
    When reporting a bug, please include:                                                                                                  
                                                                                                                                           
    * macOS version                                                                                                                        
    * Font Spy version                                                                                                                     
    * Whether the issue happens with `.moti`, `.motr`, `.motn`, or `.moef` files                                                           
    * Steps to reproduce the issue                                                                                                         
    * What you expected to happen                                                                                                          
    * What actually happened                                                                                                               
    * Screenshots or screen recordings, if helpful                                                                                         
    * A small sample template file, if you are able to share one safely                                                                    
                                                                                                                                           
    Please avoid sharing private, licensed, or client-owned template files unless you have permission.                                     
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Customer Feedback                                                                                                                   
                                                                                                                                           
    If Font Spy helps your editing, template review, or production workflow, we would greatly appreciate your support:                     
                                                                                                                                           
    ⭐ Write a review on the App Store:                                                                                                    
    https://apps.apple.com/app/id6759612223?action=write-review                                                                            
                                                                                                                                           
    Your feedback helps guide future improvements and keeps Font Spy growing.                                                              
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Download Font Spy                                                                                                                   
                                                                                                                                           
    Font Spy is available exclusively on the Mac App Store.                                                                                
                                                                                                                                           
    https://apps.apple.com/us/app/font-spy/id6759612223?mt=12                                                                              
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Product Page                                                                                                                        
                                                                                                                                           
    Learn more about Font Spy, features, pricing, and supported workflows:                                                                 
                                                                                                                                           
    https://binaryboots.com/products/font-spy.html                                                                                         
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## About Binary Boots                                                                                                                  
                                                                                                                                           
    **Binary Boots** builds high-quality macOS utilities focused on performance, usability, privacy, and clean design.                     
                                                                                                                                           
    Official website:                                                                                                                      
    https://binaryboots.com/                                                                                                               
                                                                                                                                           
    Contact:                                                                                                                               
    [contact@binaryboots.com](mailto:contact@binaryboots.com)                                                                              
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Community Standards                                                                                                                 
                                                                                                                                           
    To keep this community helpful and productive:                                                                                         
                                                                                                                                           
    * Be respectful and professional                                                                                                       
    * Keep discussions relevant to Font Spy                                                                                                
    * Search existing discussions and issues before posting duplicates                                                                     
    * Provide clear, actionable details when reporting problems                                                                            
    * Do not post private, licensed, or sensitive client files publicly                                                                    
    * Use Discussions for general questions and Issues for reproducible bugs                                                               
                                                                                                                                           
    ---                                                                                                                                    
                                                                                                                                           
    ## Thank You                                                                                                                           
                                                                                                                                           
    Thank you for using **Font Spy** and being part of the Binary Boots community.                                                         
                                                                                                                                           
    Your feedback helps us continue building focused, native, world-class tools for macOS creators.                                        
    
