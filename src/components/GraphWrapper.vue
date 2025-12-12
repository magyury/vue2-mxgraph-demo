<template>
    <div>
        <div id="toolbar">
            <button @click="downloadXML" class="toolbar-btn">
                💾 Download XML
            </button>
            <button @click="loadXML" class="toolbar-btn">
                📂 Load XML
            </button>
            <button @click="deleteSelected" class="toolbar-btn" style="background-color: #f44336;">
                🗑️ Delete Selected
            </button>
            <button @click="runTest" class="toolbar-btn" style="background-color: #FF9800;">
                🧪 Run Test
            </button>
            <input 
                type="file" 
                ref="fileInput" 
                @change="handleFileUpload" 
                accept=".xml"
                style="display: none;"
            />
        </div>
        <div id="container"></div>
        <div id="sidebar">
            <EditForm ref="form" @change="changeObjectValues" :cell-data="currentCell"/>
        </div>
    </div>
</template>

<script>
    import mxgraph from 'mxgraph';
    import EditForm from "./EditForm";

    // если планируется использовать встроенные интерфейсы то нужно указать пути к ресурсам
    const graphConfig = {
        mxBasePath: '/mx/', //Specifies the path in mxClient.basePath.
        mxImageBasePath: '/mx/images', // Specifies the path in mxClient.imageBasePath.
        mxLanguage: 'en', // Specifies the language for resources in mxClient.language.
        mxDefaultLanguage: 'en', // Specifies the default language in mxClient.defaultLanguage.
        mxLoadResources: false, // Specifies if any resources should be loaded.  Default is true.
        mxLoadStylesheets: false, // Specifies if any stylesheets should be loaded.  Default is true
    };

    const {
        mxClient, mxUtils, mxEvent, mxEditor, mxRectangle, mxGraph, mxGeometry, mxCell,
        mxImage, mxDivResizer, mxObjectCodec, mxCodecRegistry, mxConnectionHandler, mxCodec, mxGraphModel
    } = mxgraph(graphConfig);

    window.mxClient = mxClient;
    window.mxUtils = mxUtils;
    window.mxRectangle = mxRectangle;
    window.mxGraph = mxGraph;
    window.mxEvent = mxEvent;
    window.mxGeometry = mxGeometry;
    window.mxCell = mxCell;
    window.mxImage = mxImage;
    window.mxEditor = mxEditor;
    window.mxDivResizer = mxDivResizer;
    window.mxObjectCodec = mxObjectCodec;
    window.mxCodecRegistry = mxCodecRegistry;
    window.mxConnectionHandler = mxConnectionHandler;
    window.mxCodec = mxCodec;
    window.mxGraphModel = mxGraphModel;

    var editor;

    // CustomUserObject
    window.CustomUserObject = function (name, type) {
        this.name = name || 'New Name';
        this.type = type || 'New Type';
        this.clone = function () {
            return mxUtils.clone(this);
        };
    };

    // Add Note Object
    window.NoteObject = function (text) {
        this.text = text || 'New Note';
        this.isNote = true; // Flag to identify notes
        this.clone = function () {
            return mxUtils.clone(this);
        };
    };

    // Define getCodec methods AFTER both objects exist
    window.CustomUserObject.prototype.getCodec = function() {
        return mxCodecRegistry.getCodec(window.CustomUserObject);
    };

    window.NoteObject.prototype.getCodec = function() {
        return mxCodecRegistry.getCodec(window.NoteObject);
    };


    export default {
        name: 'graph-wrapper',
        components: {EditForm},
        data() {
            return {
                currentCell: null
            }
        },
        methods: {
            // Download diagram as XML
            downloadXML() {
                try {
                    let model = editor.graph.getModel();
                    let encoder = new mxCodec();
                    let result = encoder.encode(model);
                    let xml = mxUtils.getXml(result);
                    
                    // Create blob and download
                    let blob = new Blob([xml], { type: 'text/xml' });
                    let url = window.URL.createObjectURL(blob);
                    let a = document.createElement('a');
                    a.href = url;
                    a.download = 'diagram_' + new Date().getTime() + '.xml';
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    window.URL.revokeObjectURL(url);
                } catch (error) {
                    console.error('Download error:', error);
                    alert('Error downloading: ' + error.message);
                }
            },

            // Trigger file input for loading XML
            loadXML() {
                this.$refs.fileInput.click();
            },

            // Delete selected cells (nodes or edges)
            deleteSelected() {
                let cells = editor.graph.getSelectionCells();
                if (cells && cells.length > 0) {
                    let itemType = cells.length === 1 ? 'this item' : `these ${cells.length} items`;
                    if (confirm(`Are you sure you want to delete ${itemType}?`)) {
                        editor.graph.getModel().beginUpdate();
                        try {
                            editor.graph.removeCells(cells, true);
                        } finally {
                            editor.graph.getModel().endUpdate();
                        }
                        editor.graph.refresh();
                    }
                } else {
                    alert('Please select an item to delete');
                }
            },

            // Handle file upload
            handleFileUpload(event) {
                let file = event.target.files[0];
                if (!file) return;

                let reader = new FileReader();
                reader.onload = (e) => {
                    try {
                        let xml = e.target.result;
                        let doc = mxUtils.parseXml(xml);
                        let codec = new mxCodec(doc);
                        
                        // Important: Clear the model first
                        let model = editor.graph.getModel();
                        model.beginUpdate();
                        try {
                            model.clear();
                            // Decode into the model
                            codec.decode(doc.documentElement, model);
                            
                            // Ensure cell values are proper objects with methods
                            let cells = model.cells;
                            for (let id in cells) {
                                let cell = cells[id];
                                if (cell.value) {
                                    if (cell.value.isNote) {
                                        cell.value = new window.NoteObject(cell.value.text);
                                        // Ensure note style is applied
                                        if (!cell.style || !cell.style.includes('shape=note')) {
                                            cell.style = 'shape=note;fillColor=#ffffcc;strokeColor=#999999;whiteSpace=wrap;html=1;';
                                        }
                                    } else if (cell.value.name !== undefined && cell.value.type !== undefined) {
                                        cell.value = new window.CustomUserObject(cell.value.name, cell.value.type);
                                        // Ensure custom object has default vertex style (not note style)
                                        if (cell.style && cell.style.includes('shape=note')) {
                                            cell.style = null; // Use default vertex style
                                        }
                                    }
                                }
                            }
                        } finally {
                            model.endUpdate();
                        }
                        
                        // Force refresh
                        editor.graph.refresh();
                        editor.graph.view.validate();
                        editor.graph.view.refresh();
                        
                        // Reset scale and position
                        setTimeout(() => {
                            editor.graph.view.setScale(1); // Reset to 100% scale
                            editor.graph.center(true, true); // Center without scaling
                        }, 100);
                        
                        alert('Diagram loaded successfully!');
                    } catch (error) {
                        console.error('Load error:', error);
                        alert('Error loading diagram: ' + error.message);
                    }
                    
                    event.target.value = '';
                };
                reader.readAsText(file);
            },

            // изменение выбранных в отдельной панели
            // перенос объекта в среду VUE
            selectionChanged() {
                let cell = editor.graph.getSelectionCell();
                this.$set(this, 'currentCell', cell);
            },
            // возврат обновленного значения в среду mxGraph
            changeObjectValues(newCellValue) {
                editor.graph.model.setValue(this.currentCell, newCellValue);
            },
            // добавление элементов sidebar
            addSidebarIcon: function (graph, sidebar, prototype) {
                let funct = function (graph, evt) {
                    graph.stopEditing(false);

                    let pt = graph.getPointForEvent(evt);

                    let parent = graph.getDefaultParent();
                    let model = graph.getModel();

                    let v1 = model.cloneCell(prototype);

                    model.beginUpdate();
                    try {
                        v1.geometry.x = pt.x;
                        v1.geometry.y = pt.y;
                        v1.geometry.alternateBounds = new mxRectangle(0, 0, v1.geometry.width, v1.geometry.height, '');

                        graph.addCell(v1, parent);
                    } finally {
                        model.endUpdate();
                    }

                    graph.setSelectionCell(v1);
                };

                // Creates the image which is used as the sidebar icon (drag source)
                let wrapper = document.createElement('div');
                wrapper.style.cursor = 'pointer';
                wrapper.style.backgroundColor = '#c3d9ff';
                wrapper.style.margin = '10px';
                wrapper.style.width = '200px';
                wrapper.style.height = '50px';
                wrapper.style.textAlign = 'center';
                wrapper.style.display = 'flex';
                wrapper.style.flexWrap = 'wrap';
                wrapper.style.alignItems = 'center';
                wrapper.style.justifyContent = 'center';
                wrapper.style.border = '2px dashed crimson';
                wrapper.innerHTML = '<div>Custom User Object</div><div style="color: #8C8C8C">Drag me to scheme!</div>';
                sidebar.appendChild(wrapper);

                // Creates the image which is used as the drag icon (preview)
                let dragImage = wrapper.cloneNode(true);
                mxUtils.makeDraggable(wrapper, graph, funct, dragImage);
            },
            // создание и настройка редактора
            createGraph() {
                // Checks if the browser is supported
                if (!mxClient.isBrowserSupported()) {
                    // Displays an error message if the browser is not supported.
                    mxUtils.error('Browser is not supported!', 200, false);
                } else {
                    mxConnectionHandler.prototype.connectImage = new mxImage(require('../assets/handle-connect.png'), 16, 16);

                    let container = document.getElementById('container');
                    container.style.position = 'absolute';
                    container.style.overflow = 'hidden';
                    container.style.left = '250px';
                    container.style.top = '0px';
                    container.style.right = '0px';
                    container.style.bottom = '0px';
                    container.style.background = `url("${require('../assets/grid.gif')}")`;

                    let sidebar = document.getElementById('sidebar');
                    sidebar.style.position = 'absolute';
                    sidebar.style.overflow = 'hidden';
                    sidebar.style.padding = '0px';
                    sidebar.style.left = '0px';
                    sidebar.style.top = '0px';
                    sidebar.style.width = '250px';
                    sidebar.style.bottom = '0px';
                    sidebar.style.display = 'flex';
                    sidebar.style.flexDirection = 'column-reverse';
                    sidebar.style.alignItems = 'center';
                    sidebar.style.justifyContent = 'flex-end';
                    sidebar.style.backgroundColor = '#292961';

                    if (mxClient.IS_QUIRKS) {
                        document.body.style.overflow = 'hidden';
                        new mxDivResizer(container);
                        new mxDivResizer(sidebar);
                    }

                    editor = new mxEditor();
                    editor.setGraphContainer(container);

                    // глобальное управление подключениями
                    editor.graph.setConnectable(true);
                    editor.graph.setCellsDisconnectable(true);
                    editor.graph.setPanning(true);
                    editor.graph.setAllowDanglingEdges(false);

                    // изменение выбранных в отдельной панели
                    editor.graph.getSelectionModel().addListener(mxEvent.CHANGE, () => {
                        this.selectionChanged();
                    });
                    this.selectionChanged();

                    editor.graph.centerZoom = false;
                    editor.graph.swimlaneNesting = false;
                    editor.graph.dropEnabled = true;

                    // Fields are dynamically created HTML labels
                    editor.graph.isHtmlLabel = function (cell) {
                        return !this.isSwimlane(cell) &&
                            !this.model.isEdge(cell);
                    };

                    // not editable
                    editor.graph.isCellEditable = function () {
                        return false
                    };

                    // Returns the name property of the user object for the label
                    editor.graph.convertValueToString = function (cell) {
                        if (cell && cell.value != null) {
                            // Handle notes
                            if (cell.value.isNote) {
                                return cell.value.text || 'New Note';
                            }
                            // Handle custom objects
                            if (cell.value.name != null) {
                                return cell.value.name;
                            }
                        }
                        return '';
                    };

                    // Creates a dynamic HTML label for properties
                    editor.graph.getLabel = function (cell) {
                        if (cell && this.isHtmlLabel(cell) && cell.value) {
                            // Handle notes with rich text
                            if (cell.value.isNote) {
                                return '<div style="padding: 10px; word-wrap: break-word; white-space: normal; overflow: auto;">' + 
                                       (cell.value.text || 'New Note') + 
                                       '</div>';
                            }
                            
                            // Handle custom user objects
                            if (cell.value.name != null) {
                                return '<div style="padding: 5px;">' +
                                       '<div><b>Name:</b> ' + mxUtils.htmlEntities(cell.value.name) + '</div>' +
                                       '<div><b>Type:</b> ' + mxUtils.htmlEntities(cell.value.type) + '</div>' +
                                       '</div>';
                            }
                        }

                        return mxGraph.prototype.getLabel.apply(this, arguments);
                    };

                    // Adds sidebar icon for the propertie object
                    let customObject = new window.CustomUserObject();

                    let object = new mxCell(customObject, new mxGeometry(0, 0, 200, 50), '');
                    object.setVertex(true);
                    object.setConnectable(true);

                    this.addSidebarIcon(editor.graph, sidebar, object);

                    // Add note prototype after creating editor
                    let notePrototype = new mxCell(new window.NoteObject(), new mxGeometry(0, 0, 200, 100), 'shape=note;fillColor=#ffffcc;strokeColor=#999999;whiteSpace=wrap;html=1;');
                    notePrototype.vertex = true;

                    // Add sidebar icon for notes
                    this.addNoteIcon(editor.graph, document.getElementById('sidebar'), notePrototype);
                }
            },

            // Add note icon to sidebar
            addNoteIcon: function (graph, sidebar, prototype) {
                let funct = function (graph, evt) {
                    graph.stopEditing(false);

                    let pt = graph.getPointForEvent(evt);
                    let parent = graph.getDefaultParent();
                    let model = graph.getModel();
                    let v1 = model.cloneCell(prototype);

                    model.beginUpdate();
                    try {
                        v1.geometry.x = pt.x;
                        v1.geometry.y = pt.y;
                        graph.addCell(v1, parent);
                    } finally {
                        model.endUpdate();
                    }

                    graph.setSelectionCell(v1);
                };

                let wrapper = document.createElement('div');
                wrapper.style.cursor = 'pointer';
                wrapper.style.backgroundColor = '#ffffcc';
                wrapper.style.margin = '10px';
                wrapper.style.width = '200px';
                wrapper.style.height = '50px';
                wrapper.style.textAlign = 'center';
                wrapper.style.display = 'flex';
                wrapper.style.flexWrap = 'wrap';
                wrapper.style.alignItems = 'center';
                wrapper.style.justifyContent = 'center';
                wrapper.style.border = '2px dashed #999999';
                wrapper.innerHTML = '<div>📝 Note</div><div style="color: #8C8C8C">Drag me to scheme!</div>';
                sidebar.appendChild(wrapper);

                let dragImage = wrapper.cloneNode(true);
                mxUtils.makeDraggable(wrapper, graph, funct, dragImage);
            },

            // настройка параметров
            init() {
                //////////////////////////////////////////
                // КОДЕКИ КАСТОМНЫХ ПОЛЕЙ для импорта экспорта
                //////////////////////////////////////////
                
                // CustomUserObject Codec
                let codecCustomUserObject = new mxObjectCodec(new window.CustomUserObject());
    
                codecCustomUserObject.encode = function (enc, obj) {
                    let node = enc.document.createElement('CustomUserObject');
                    mxUtils.setTextContent(node, JSON.stringify({
                        name: obj.name,
                        type: obj.type
                    }));
                    return node;
                };
    
                codecCustomUserObject.decode = function (dec, node, into) {
                    let obj = JSON.parse(mxUtils.getTextContent(node));
                    return new window.CustomUserObject(obj.name, obj.type);
                };
    
                mxCodecRegistry.register(codecCustomUserObject);

                // NoteObject Codec  
                let codecNoteObject = new mxObjectCodec(new window.NoteObject());
    
                codecNoteObject.encode = function (enc, obj) {
                    let node = enc.document.createElement('NoteObject');
                    mxUtils.setTextContent(node, JSON.stringify({
                        text: obj.text,
                        isNote: obj.isNote
                    }));
                    return node;
                };
    
                codecNoteObject.decode = function (dec, node, into) {
                    let obj = JSON.parse(mxUtils.getTextContent(node));
                    return new window.NoteObject(obj.text);
                };
    
                mxCodecRegistry.register(codecNoteObject);
                
                // CRITICAL: Override getCodec to explicitly route based on object properties
                const originalGetCodec = mxCodecRegistry.getCodec;
                mxCodecRegistry.getCodec = function(ctor) {
                    // If ctor is an instance (object), check its properties
                    if (ctor && typeof ctor === 'object') {
                        // Check for NoteObject first (more specific check)
                        if (ctor.isNote === true) {
                            return codecNoteObject;
                        }
                        // Check for CustomUserObject (has name and type, but not isNote)
                        if (ctor.name !== undefined && ctor.type !== undefined && !ctor.isNote) {
                            return codecCustomUserObject;
                        }
                    }
                    // Check by constructor function
                    if (ctor === window.CustomUserObject) {
                        return codecCustomUserObject;
                    }
                    if (ctor === window.NoteObject) {
                        return codecNoteObject;
                    }
                    // Fall back to original behavior
                    return originalGetCodec.call(this, ctor);
                };

                this.createGraph();
            },

            // Test function with XML preview
            runTest() {
                console.log('=== Running GraphWrapper Tests ===\n');
                
                // Test 1: Create objects
                console.log('Test 1: Creating test objects...');
                const parent = editor.graph.getDefaultParent();
                const model = editor.graph.getModel();
                model.beginUpdate();
                try {
                    // Add custom object
                    const customObj = new window.CustomUserObject('Test Process', 'HTTP POST');
                    const cell1 = editor.graph.insertVertex(parent, null, customObj, 100, 100, 200, 50);
                    console.log('✓ Custom object created:', cell1.value);
                    
                    // Add note
                    const noteObj = new window.NoteObject('<p><strong>Test Note</strong></p><p>Rich text content</p>');
                    const cell2 = editor.graph.insertVertex(parent, null, noteObj, 100, 200, 200, 100, 'shape=note;fillColor=#ffffcc;strokeColor=#999999;whiteSpace=wrap;html=1;');
                    console.log('✓ Note created:', cell2.value);
                    
                    // Add connection
                    editor.graph.insertEdge(parent, null, '', cell1, cell2);
                    console.log('✓ Connection created');
                } finally {
                    model.endUpdate();
                }
                
                // Test 2: Export XML
                console.log('\nTest 2: Testing XML export...');
                const encoder = new mxCodec();
                const result = encoder.encode(model);
                const xml = mxUtils.getXml(result);
                console.log('✓ XML exported, length:', xml.length);
                console.log('✓ Contains CustomUserObject:', xml.includes('CustomUserObject'));
                console.log('✓ Contains NoteObject:', xml.includes('NoteObject'));
                
                // Debug: Show actual XML
                console.log('\n--- Full XML Content ---');
                console.log(xml);
                console.log('--- End XML ---\n');
                
                // Test 3: Clear and Import
                console.log('\nTest 3: Testing XML import...');
                model.beginUpdate();
                try {
                    model.clear();
                    console.log('✓ Graph cleared');
                    
                    const doc = mxUtils.parseXml(xml);
                    const codec = new mxCodec(doc);
                    codec.decode(doc.documentElement, model);
                    console.log('✓ XML decoded');
                    
                    // Restore cell values with proper constructors
                    const cells = model.cells;
                    for (let id in cells) {
                        let cell = cells[id];
                        if (cell.value) {
                            if (cell.value.isNote) {
                                cell.value = new window.NoteObject(cell.value.text);
                            } else if (cell.value.name !== undefined && cell.value.type !== undefined) {
                                cell.value = new window.CustomUserObject(cell.value.name, cell.value.type);
                            }
                        }
                    }
                    console.log('✓ Cell values restored');
                } finally {
                    model.endUpdate();
                }
                
                editor.graph.refresh();
                editor.graph.view.validate();
                editor.graph.view.refresh();
                console.log('✓ Graph refreshed');
                
                // Test 4: Verify loaded data
                console.log('\nTest 4: Verifying loaded data...');
                const cells = model.cells;
                let customCount = 0;
                let noteCount = 0;
                let totalCells = 0;
                
                for (let id in cells) {
                    const cell = cells[id];
                    totalCells++;
                    console.log(`Cell ${id}:`, cell.value);
                    if (cell.value) {
                        if (cell.value.name !== undefined) {
                            customCount++;
                            console.log('  -> Found custom object:', cell.value.name);
                        }
                        if (cell.value.isNote) {
                            noteCount++;
                            console.log('  -> Found note:', cell.value.text?.substring(0, 50));
                        }
                    }
                }
                
                console.log('\n✓ Total cells:', totalCells);
                console.log('✓ Custom objects found:', customCount);
                console.log('✓ Notes found:', noteCount);
                
                console.log('\n=== All Tests Completed ===');
                
                const passed = customCount > 0 && noteCount > 0;
                if (passed) {
                    alert('✓ All tests PASSED! Check console for details.');
                } else {
                    alert('✗ Tests FAILED! Check console for XML content in console.');
                }
            }
        },
        mounted() {
            this.init();
        }
    }
</script>

<style scoped>
#toolbar {
    position: absolute;
    top: 10px;
    left: 260px;
    z-index: 1000;
    display: flex;
    gap: 10px;
}

.toolbar-btn {
    padding: 10px 20px;
    background-color: #4CAF50;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    font-size: 14px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.2);
    transition: background-color 0.3s;
}

.toolbar-btn:hover {
    background-color: #45a049;
}

.toolbar-btn:active {
    transform: translateY(1px);
}
</style>
