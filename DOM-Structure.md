    // Outermost Div is passed to igv.createBrowser()
    // igv.createBrowser(document.getElementById('my-div'), config)
    div id my-div 

    // Container Div of igv.js application DOM
    div class igv-root-div
    
        // Navigation Bar: search, zoom in/out, track labels show/hide
        div id igvControlDiv
            div class igvNavigation

                div class igv-logo

                div class igvNavigationSearch
                    input class igvNavigationSearchInput
                    i class igv-app-icon fa fa-search
                    div class igvNavigationSearchResults
                        table class igvNavigationSearchResultsTable
            
                div class igv-windowsizepanel-content-div

                div class igvNavigationZoom
                    i class fa fa-minus-circle
                    i class fa fa-plus-circle

                div class igv-toggle-track-labels
                    hide labels
            
        // Div containing all track related content
        div class igv-content-div

            // Ideogram
            div
                div class igv-ideogram-left-shim
                div class igv-ideogram-content-div
                    canvas

            // Track Container
            div class igv-track-container-div

                // Cursor tracking guide
                div class igv-cursor-tracking-guide
                
                // Center guide
                div igv-center-guide
                
                // Genomic Ruler
                div class igv-track-div
                    div igv-viewport-container
                        div class igv-viewport-div
                            div class igv-viewport-content-div
                            
                                // Whole genome ruler
                                div class igv-whole-genome-container
                                    div
                                        span                                      
                                        ...                                        
                                    div
                                        span                                   
                                                                    
                                // Chromosome ruler
                                canvas
                                div class igv-ruler-sweeper-div
                           
                        div class igv-scrollbar-outer-div
                            
                        div class igv-track-drag-scrim
                                          
                    div class igv-track-manipulation-handle

                // Reference Sequence
                div class igv-track-div
                    div igv-viewport-container
                        div class igv-viewport-div igv-viewport-sequence
                            div class igv-viewport-content-div
                                canvas
                                div zoom-in-notice-container
                                div igv-viewport-spinner
                                
                        div class igv-scrollbar-outer-div
                            div class igv-scrollbar-inner-div                     
                            div class igv-track-drag-scrim
                                   
                    div class igv-track-manipulation-handle
                    



	            // Any Data Track
	            div class gv-track-div
	            

                // Left-hand Gutter - Render axes here
                div class igv-left-hand-gutter
                    canvas
                    
                // Track viewport container
                div class igv-viewport-container igv-viewport-container-shim
        
                    // Track viewport
                    div class igv-viewport-div
                        div class igv-viewport-content-div
        
                            // Data is rendered on canvas
                            canvas
        
                            // Notify user to zoom in to see data features
                            div class zoom-in-notice-container
        
                        // Track label
                        div class igv-track-label
        
                        // Data loading progress spinner
                        div class igv-viewport-spinner
                            i class fa fa-spinner fa-fw
        
                    // Track scrollbar
                    div class igv-scrollbar-outer-div
        
                    // Track drag overlay
                    div class igv-track-drag-scrim
                
                // Righthand gutter. Track menu is positioned here
                div class igv-right-hand-gutter
                    i class fa fa-gear
        
                // Track drag handle
                div class igv-track-manipulation-handle
        
                // Track color picker
                div class igv-colorpicker-container
                    
                    // close button
                    div
                        div class igv-colorpicker-menu-close-button
                            i class fa fa-times
                                           
                    // color tiles
                    div class igv-color-swatch
                        i class fa fa-square fa-lg   
                                        
                            ...
                                                                            
                    div class igv-color-swatch">
                        i class fa fa-square fa-lg
                        
