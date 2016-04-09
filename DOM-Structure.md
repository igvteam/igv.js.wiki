    <!-- outermost div passed to igv.createBrowser(document.getElementById("myDiv"), configuration-object)-->
    <div id="myDiv"> 

    <!--  container div of igv.js application DOM -->
    <div class="igv-root-div">
    
        <!-- navigation bar: search, length, zoom-in/zoom-out, hide/show track labels -->
        <div id="igvControlDiv">
            <div class="igvNavigation">
                <div class="igv-logo">

                </div>
                <div class="igvNavigationSearch">
                    <input class="igvNavigationSearchInput" type="text" placeholder="Locus Search">
                    <i class="igv-app-icon fa fa-search fa-18px shim-left-6"></i>
                    <div class="igvNavigationSearchResults">
                        <table class="igvNavigationSearchResultsTable"></table>
                    </div>
                </div>
                <div class="igv-windowsizepanel-content-div">237 mb</div>
                <div class="igvNavigationZoom">
                    <i class="fa fa-minus-circle igv-app-icon fa-24px"></i>
                    <i class="fa fa-plus-circle  igv-app-icon fa-24px"></i>
                </div>
                <div class="igv-toggle-track-labels">
                    hide labels
                </div>
            </div>
        </div>

        <!--  div containing track related content -->
        <div class="igv-content-div">

            <!-- ideogram -->
            <div>
                <div class="igv-ideogram-content-div">
                    <canvas class="igv-ideogram-canvas" width="1125" height="32"></canvas>
                </div>
            </div>

            <!-- track container -->
            <div class="igv-track-container-div">

                <!--  ruler track -->
                <div class="igv-track-div" data-ruler-track="rulerTrack">
                    <div class="igv-viewport-div">
                        <div class="igv-content-div">
                            <canvas class="igv-content-canvas"></canvas>
                            <div class="igv-ruler-sweeper-div"></div>
                        </div>
                        <div class="igv-scrollbar-outer-div">
                            <div class="igv-scrollbar-inner-div"></div>
                        </div>
                        <div class="igv-track-drag-scrim"></div>
                    </div>
                    <div class="igv-spinner-container">
                        <i class="fa fa-spinner fa-spin"></i>
                    </div>
                    <div class="igv-track-manipulation-handle"></div>
                </div>

                <!--  reference sequence track -->
                <div class="igv-track-div">
                    <div class="igv-viewport-div">
                        <div class="igv-content-div">
                            <canvas class="igv-content-canvas"></canvas>
                        </div>
                        <div class="igv-scrollbar-outer-div">
                            <div class="igv-scrollbar-inner-div"></div>
                        </div>
                        <div class="igv-track-drag-scrim"></div>
                    </div>
                    <div class="igv-spinner-container">
                        <i class="fa fa-spinner fa-spin"></i>
                    </div>
                    <div class="igv-track-manipulation-handle"></div>
                </div>

                <!--  gene track -->
                <div class="igv-track-div">

                    <!-- left hand gutter - render axes here -->
                    <div class="igv-left-hand-gutter">
                        <canvas class="igv-track-control-canvas" width="50" height="100"></canvas>
                    </div>

                    <!-- viewport - vertical scroll bar, track label,  -->
                    <div class="igv-viewport-div">
                        <div class="igv-content-div">
                            <canvas class="igv-content-canvas"></canvas>
                        </div>
                        <div class="igv-scrollbar-outer-div">
                            <div class="igv-scrollbar-inner-div"></div>
                        </div>
                        <div class="igv-track-label">Genes</div>
                        <div class="igv-track-drag-scrim"></div>
                    </div>

                    <!-- right hand gutter - track menu is here -->                    
                    <div class="igv-right-hand-gutter">
                        <i class="fa fa-gear fa-20px igv-track-menu-gear igv-app-icon"></i>
                    </div>

                    <!-- spinner - track data loading progress spinner -->                          
                    <div class="igv-spinner-container">
                        <i class="fa fa-spinner fa-spin"></i>
                    </div>

                    <!-- track manipulation handle - drag the track to vertically reposition -->                          
                    <div class="igv-track-manipulation-handle"></div>
                </div>

            </div>
            
        </div>
    </div>

</div>