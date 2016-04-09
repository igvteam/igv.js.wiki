> <!-- outermost div passed to igv.createBrowser(outermost-div, configuration-object)-->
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

            <!-- track container wraps all tracks -->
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
                    <div class="igv-right-hand-gutter">
                        <i class="fa fa-gear fa-20px igv-track-menu-gear igv-app-icon"></i>
                    </div>
                    <div class="igv-spinner-container">
                        <i class="fa fa-spinner fa-spin"></i>
                    </div>
                    <div class="igv-track-manipulation-handle"></div>
                </div>

            </div>

            <div class="igvUserFeedback">
                <div class="igvUserFeedbackHeader">
                    <i class="fa fa-exclamation-triangle fa-20px igvUserFeedbackAlert"></i>
                    <i class="fa fa-times-circle fa-20px igvUserFeedbackDismiss"></i>
                </div>
                <div class="igvUserFeedbackBodyCopy"></div>
            </div>

            <div class="igv-popover ui-draggable ui-draggable-handle" id="igv-popover">
                <div class="igv-popoverHeader">
                    <div class="igv-dialog-close-container">
                        <i class="fa fa-times igv-dialog-close-fa"></i>
                    </div>
                </div>
                <div class="kinetic-active"></div>
            </div>
            
        </div>
    </div>

</div>
