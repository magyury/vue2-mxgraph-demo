<template>
    <div style="padding: 0 15px 0 10px; font-size: 14px; width: 200px; margin-top: 2em">
        <div>
            <strong style="color: white">Edit Form:</strong>
        </div>
        <hr/>
        <div v-if="cellData && cellData.value">
            <!-- Note editing with Rich Text -->
            <div v-if="cellData.value.isNote">
                <div style="display: block;padding-top: 5px; align-items: baseline">
                    <div style="width: 150px; color: white; margin-bottom: 5px">
                        Note Text:
                    </div>
                    <div style="flex: auto">
                        <div ref="editor" style="background: white; min-height: 200px;"></div>
                    </div>
                </div>
            </div>
            <!-- Regular object editing -->
            <div v-else>
                <div style="display: block;padding-top: 5px; align-items: baseline">
                    <div style="width: 150px; color: white">
                        Name:
                    </div>
                    <div style="flex: auto">
                        <input @focus="$event.target.select()" type="text" @input="debounce_change"
                               v-model="cellData.value.name"/>
                    </div>
                </div>
                <div style="display: block;padding-top: 5px; align-items: baseline">
                    <div style="width: 150px; color: white">
                        Type:
                    </div>
                    <div style="flex: auto">
                        <input @focus="$event.target.select()" type="text" @input="debounce_change"
                               v-model="cellData.value.type"/>
                    </div>
                </div>
            </div>
        </div>
        <div style="text-align: center; color: white; padding-top: 5px" v-else>
            No object selected
        </div>
        <hr/>
    </div>
</template>

<script>
    import debounce from '../helpers/debounce'
    import Quill from 'quill'
    import 'quill/dist/quill.snow.css'

    export default {
        name: 'EditForm',
        props: {
            cellData: {
                type: Object
            }
        },
        data() {
            return {
                quillEditor: null,
                isUpdating: false,
                currentCellId: null,
                initialized: false
            }
        },
        watch: {
            cellData: {
                handler(newVal, oldVal) {
                    if (newVal && newVal.value && newVal.value.isNote) {
                        const cellId = newVal.id || newVal;
                        
                        // Only initialize if it's a new cell
                        if (cellId !== this.currentCellId) {
                            this.currentCellId = cellId;
                            this.initialized = false;
                            this.$nextTick(() => {
                                this.initQuillEditor();
                            });
                        }
                        // Don't update content if already initialized - let user type
                    } else {
                        // Handle regular custom objects
                        const cellId = newVal ? (newVal.id || newVal) : null;
                        this.currentCellId = cellId;
                        this.initialized = false;
                        if (this.quillEditor) {
                            this.destroyQuillEditor();
                        }
                    }
                },
                deep: true
            }
        },
        methods: {
            initQuillEditor() {
                // Completely destroy existing editor first
                if (this.quillEditor) {
                    this.destroyQuillEditor();
                }

                if (!this.$refs.editor) return;

                // Clear any existing content
                this.$refs.editor.innerHTML = '';

                // Initialize new Quill editor
                this.quillEditor = new Quill(this.$refs.editor, {
                    theme: 'snow',
                    modules: {
                        toolbar: [
                            ['bold', 'italic', 'underline', 'strike'],
                            ['blockquote', 'code-block'],
                            [{ 'header': 1 }, { 'header': 2 }],
                            [{ 'list': 'ordered'}, { 'list': 'bullet' }],
                            [{ 'color': [] }, { 'background': [] }],
                            ['clean']
                        ]
                    }
                });

                // Set initial content only once
                if (this.cellData && this.cellData.value && this.cellData.value.text) {
                    this.isUpdating = true;
                    this.quillEditor.root.innerHTML = this.cellData.value.text;
                    this.isUpdating = false;
                }

                this.initialized = true;

                // Listen for changes
                this.quillEditor.on('text-change', () => {
                    if (!this.isUpdating && this.initialized) {
                        this.debounce_change();
                    }
                });
            },

            destroyQuillEditor() {
                if (this.quillEditor) {
                    // Remove event listeners
                    this.quillEditor.off('text-change');
                    
                    // Get the toolbar element and remove it
                    const toolbar = this.quillEditor.getModule('toolbar');
                    if (toolbar && toolbar.container) {
                        toolbar.container.remove();
                    }
                    
                    // Disable and clear the editor
                    this.quillEditor.disable();
                    this.quillEditor = null;
                }
                
                // Completely clear the container
                if (this.$refs.editor) {
                    // Remove all child nodes (including leftover toolbars)
                    while (this.$refs.editor.firstChild) {
                        this.$refs.editor.removeChild(this.$refs.editor.firstChild);
                    }
                    this.$refs.editor.innerHTML = '';
                    
                    // Remove any Quill-specific classes
                    this.$refs.editor.className = '';
                }
            },

            // eliminate frequent requests
            debounce_change: debounce(function () {
                if (this.cellData && this.cellData.value) {
                    if (this.cellData.value.isNote && this.quillEditor) {
                        // Update note text from Quill editor
                        this.cellData.value.text = this.quillEditor.root.innerHTML;
                    }
                    // notify about changes for both notes and regular objects
                    this.$emit('change', this.cellData.value);
                }
            }, 200)
        },
        beforeDestroy() {
            this.destroyQuillEditor();
        }
    }
</script>

<style>
/* Quill editor styling */
.ql-toolbar {
    background: #f3f3f3;
    border-radius: 5px 5px 0 0;
}

.ql-container {
    border-radius: 0 0 5px 5px;
    font-size: 14px;
}

.ql-editor {
    min-height: 150px;
}
</style>
