# hey-i-am-here
import os
import shutil
import tkinter as tk
from tkinter import ttk, filedialog, messagebox
from pathlib import Path
import threading
from datetime import datetime

class FileOrganizer:
    def __init__(self, root):
        self.root = root
        self.root.title("File Organizer Pro - Dark Edition")
        self.root.geometry("1200x700")
        
        # Modern color palette with perfect contrast
        # Background: Rich warm dark that contrasts well with light buttons
        self.bg_color = "#0f172a"  # Deep slate (darker but not black)
        self.secondary_bg = "#1e293b"  # Lighter slate for cards
        self.tertiary_bg = "#334155"  # Even lighter for hover states
        self.card_bg = "#1e293b"  # Card background
        self.header_bg = "#0f172a"  # Header background
        
        # Vibrant button colors with high contrast against dark bg
        self.primary_btn_color = "#3b82f6"  # Bright blue
        self.primary_btn_hover = "#60a5fa"  # Lighter blue
        self.primary_btn_text = "#ffffff"
        
        self.success_btn_color = "#10b981"  # Emerald green
        self.success_btn_hover = "#34d399"  # Lighter emerald
        self.success_btn_text = "#ffffff"
        
        self.warning_btn_color = "#f59e0b"  # Amber
        self.warning_btn_hover = "#fbbf24"  # Lighter amber
        self.warning_btn_text = "#ffffff"
        
        self.danger_btn_color = "#ef4444"  # Bright red
        self.danger_btn_hover = "#f87171"  # Lighter red
        self.danger_btn_text = "#ffffff"
        
        self.secondary_btn_color = "#475569"  # Slate gray
        self.secondary_btn_hover = "#64748b"  # Lighter slate
        self.secondary_btn_text = "#f1f5f9"
        
        # Text colors for contrast
        self.text_color = "#f1f5f9"  # Almost white
        self.secondary_text = "#94a3b8"  # Soft gray
        self.accent_text = "#60a5fa"  # Light blue accent
        
        # Additional UI colors
        self.entry_bg = "#1e293b"
        self.entry_fg = "#f1f5f9"
        self.tree_bg_even = "#1e293b"
        self.tree_bg_odd = "#162236"
        self.status_bg = "#0f172a"
        
        self.root.configure(bg=self.bg_color)
        
        # Configure custom fonts - Smaller Algerian for main heading
        try:
            # Try to use Algerian font for main heading (smaller size)
            self.title_font = ("Algerian", 16, "bold")
        except:
            # Fallback to alternative decorative fonts if Algerian not available
            self.title_font = ("Segoe UI", 16, "bold")
        
        self.subtitle_font = ("Segoe UI", 9, "italic")
        self.button_font = ("Segoe UI", 9, "bold")
        self.body_font = ("Segoe UI", 9)
        self.tree_font = ("Segoe UI", 9)
        self.heading_font = ("Algerian", 12)  # For section headings
        self.credit_font = ("Segoe UI", 8, "italic")  # Font for credit text
        
        # Variables
        self.source_dir = tk.StringVar()
        self.organizing = False
        self.categories = {
            "Images": ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.tiff', '.webp', '.svg', '.ico'],
            "Documents": ['.pdf', '.doc', '.docx', '.txt', '.rtf', '.odt', '.md', '.tex', '.wpd'],
            "Spreadsheets": ['.xls', '.xlsx', '.csv', '.ods', '.numbers'],
            "Presentations": ['.ppt', '.pptx', '.odp', '.key'],
            "Archives": ['.zip', '.rar', '.7z', '.tar', '.gz', '.bz2', '.xz', '.iso'],
            "Audio": ['.mp3', '.wav', '.flac', '.aac', '.ogg', '.m4a', '.wma'],
            "Video": ['.mp4', '.avi', '.mkv', '.mov', '.wmv', '.flv', '.webm', '.m4v'],
            "Code": ['.py', '.js', '.html', '.css', '.cpp', '.c', '.java', '.php', '.rb', '.go', '.swift', '.kt', '.ts', '.jsx', '.tsx', '.json', '.xml', '.yaml', '.yml'],
            "Executables": ['.exe', '.msi', '.app', '.deb', '.rpm', '.sh', '.bat', '.cmd'],
            "Fonts": ['.ttf', '.otf', '.woff', '.woff2', '.eot'],
            "CAD_3D": ['.stl', '.obj', '.fbx', '.dwg', '.dxf', '.3ds', '.blend'],
            "Other": []
        }
        
        # Additional patterns for better categorization
        self.name_patterns = {
            "Documents": ['readme', 'document', 'report', 'notes', 'letter', 'invoice', 'receipt'],
            "Code": ['script', 'main', 'app', 'config', 'setup', 'Makefile', 'Dockerfile'],
            "Images": ['photo', 'img', 'image', 'screenshot', 'picture', 'pic']
        }
        
        self.setup_ui()
        
    def setup_ui(self):
        # Configure styles
        style = ttk.Style()
        style.theme_use('clam')
        
        # Custom styles for dark theme with contrast
        style.configure('Dark.TFrame', background=self.bg_color)
        style.configure('Card.TFrame', background=self.card_bg)
        style.configure('Dark.TLabel', background=self.bg_color, foreground=self.text_color, font=self.body_font)
        style.configure('Title.TLabel', background=self.bg_color, foreground=self.accent_text, font=self.title_font)
        style.configure('Subtitle.TLabel', background=self.bg_color, foreground=self.secondary_text, font=self.subtitle_font)
        
        # Button styles with vibrant colors
        style.configure('Primary.TButton', 
                       background=self.primary_btn_color, 
                       foreground=self.primary_btn_text,
                       borderwidth=0, 
                       focuscolor='none', 
                       font=self.button_font,
                       padding=(15, 8))
        style.map('Primary.TButton',
                 background=[('active', self.primary_btn_hover), ('pressed', self.primary_btn_color)])
        
        style.configure('Success.TButton', 
                       background=self.success_btn_color, 
                       foreground=self.success_btn_text,
                       borderwidth=0, 
                       focuscolor='none', 
                       font=self.button_font,
                       padding=(12, 8))
        style.map('Success.TButton',
                 background=[('active', self.success_btn_hover), ('pressed', self.success_btn_color)])
        
        style.configure('Warning.TButton', 
                       background=self.warning_btn_color, 
                       foreground=self.warning_btn_text,
                       borderwidth=0, 
                       focuscolor='none', 
                       font=self.button_font,
                       padding=(12, 8))
        style.map('Warning.TButton',
                 background=[('active', self.warning_btn_hover), ('pressed', self.warning_btn_color)])
        
        style.configure('Danger.TButton', 
                       background=self.danger_btn_color, 
                       foreground=self.danger_btn_text,
                       borderwidth=0, 
                       focuscolor='none', 
                       font=self.button_font,
                       padding=(12, 8))
        style.map('Danger.TButton',
                 background=[('active', self.danger_btn_hover), ('pressed', self.danger_btn_color)])
        
        style.configure('Secondary.TButton', 
                       background=self.secondary_btn_color, 
                       foreground=self.secondary_btn_text,
                       borderwidth=0, 
                       focuscolor='none', 
                       font=self.body_font,
                       padding=(8, 6))
        style.map('Secondary.TButton',
                 background=[('active', self.secondary_btn_hover), ('pressed', self.secondary_btn_color)])
        
        # Main container with reduced padding
        main_container = tk.Frame(self.root, bg=self.bg_color)
        main_container.pack(fill=tk.BOTH, expand=True, padx=15, pady=10)
        
        # Compact Header section
        header_frame = tk.Frame(main_container, bg=self.bg_color)
        header_frame.pack(fill=tk.X, pady=(0, 10))
        
        # Compact title container
        title_container = tk.Frame(header_frame, bg=self.bg_color)
        title_container.pack()
        
        # Main title with Algerian font
        title_label = tk.Label(title_container, text="📁 FILE ORGANIZER PRO", 
                              font=self.title_font, bg=self.bg_color, fg=self.accent_text)
        title_label.pack()
        
        # Subtitle with creator credit - Updated with "created by Faiz Ahmed"
        subtitle_frame = tk.Frame(title_container, bg=self.bg_color)
        subtitle_frame.pack(pady=(3, 0))
        
        subtitle_label = tk.Label(subtitle_frame, text="Intelligent File Organization System", 
                                 font=self.subtitle_font, bg=self.bg_color, fg=self.secondary_text)
        subtitle_label.pack(side=tk.LEFT)
        
        # Add separator dot
        dot_label = tk.Label(subtitle_frame, text=" • ", 
                            font=self.subtitle_font, bg=self.bg_color, fg=self.primary_btn_color)
        dot_label.pack(side=tk.LEFT)
        
        # Creator credit with special styling
        credit_label = tk.Label(subtitle_frame, text="created by Faiz Ahmed", 
                               font=self.credit_font, bg=self.bg_color, fg=self.success_btn_color)
        credit_label.pack(side=tk.LEFT)
        
        # Thin decorative line
        line_frame = tk.Frame(main_container, bg=self.primary_btn_color, height=1)
        line_frame.pack(fill=tk.X, pady=(5, 10))
        
        # Compact Directory selection card
        dir_card = tk.Frame(main_container, bg=self.card_bg, relief=tk.FLAT, bd=0)
        dir_card.pack(fill=tk.X, pady=(0, 8))
        
        # Reduced padding inside card
        dir_padding = tk.Frame(dir_card, bg=self.card_bg)
        dir_padding.pack(fill=tk.BOTH, expand=True, padx=10, pady=8)
        
        dir_label = tk.Label(dir_padding, text="📂 TARGET DIRECTORY", 
                            font=self.button_font, bg=self.card_bg, fg=self.text_color)
        dir_label.pack(anchor=tk.W, pady=(0, 5))
        
        dir_entry_frame = tk.Frame(dir_padding, bg=self.card_bg)
        dir_entry_frame.pack(fill=tk.X)
        
        dir_entry = tk.Entry(dir_entry_frame, textvariable=self.source_dir, font=self.body_font, 
                            bg=self.entry_bg, fg=self.entry_fg, insertbackground=self.text_color,
                            relief=tk.FLAT, highlightthickness=1, highlightcolor=self.primary_btn_color,
                            highlightbackground=self.tertiary_bg)
        dir_entry.pack(side=tk.LEFT, fill=tk.X, expand=True, padx=(0, 8), ipady=6)
        
        browse_btn = ttk.Button(dir_entry_frame, text="📂 BROWSE", style='Secondary.TButton', 
                               command=self.browse_directory)
        browse_btn.pack(side=tk.RIGHT)
        
        # Compact stats card
        stats_card = tk.Frame(main_container, bg=self.card_bg, relief=tk.FLAT)
        stats_card.pack(fill=tk.X, pady=(0, 8))
        
        stats_padding = tk.Frame(stats_card, bg=self.card_bg)
        stats_padding.pack(fill=tk.BOTH, expand=True, padx=10, pady=6)
        
        self.stats_label = tk.Label(stats_padding, text="✓ Ready to organize", 
                                   font=self.body_font, bg=self.card_bg, fg=self.secondary_text)
        self.stats_label.pack()
        
        # Compact Action buttons
        action_card = tk.Frame(main_container, bg=self.card_bg)
        action_card.pack(fill=tk.X, pady=(0, 8))
        
        action_padding = tk.Frame(action_card, bg=self.card_bg)
        action_padding.pack(fill=tk.BOTH, expand=True, padx=10, pady=8)
        
        button_container = tk.Frame(action_padding, bg=self.card_bg)
        button_container.pack()
        
        self.organize_btn = ttk.Button(button_container, text="🚀 START", style='Primary.TButton',
                                      command=self.start_organization)
        self.organize_btn.pack(side=tk.LEFT, padx=3)
        
        preview_btn = ttk.Button(button_container, text="👁️ PREVIEW", style='Success.TButton',
                                command=self.preview_changes)
        preview_btn.pack(side=tk.LEFT, padx=3)
        
        reset_btn = ttk.Button(button_container, text="🔄 RESET", style='Warning.TButton',
                              command=self.reset_view)
        reset_btn.pack(side=tk.LEFT, padx=3)
        
        clear_btn = ttk.Button(button_container, text="🗑️ CLEAR", style='Danger.TButton',
                              command=self.clear_all)
        clear_btn.pack(side=tk.LEFT, padx=3)
        
        # Compact Progress bar
        progress_card = tk.Frame(main_container, bg=self.card_bg)
        progress_card.pack(fill=tk.X, pady=(0, 8))
        
        progress_padding = tk.Frame(progress_card, bg=self.card_bg)
        progress_padding.pack(fill=tk.BOTH, expand=True, padx=10, pady=6)
        
        self.progress = ttk.Progressbar(progress_padding, mode='indeterminate', length=400,
                                        style='Accent.Horizontal.TProgressbar')
        self.progress.pack()
        
        # Configure progress bar style
        style.configure('Accent.Horizontal.TProgressbar', background=self.primary_btn_color,
                       troughcolor=self.tertiary_bg, bordercolor=self.card_bg, lightcolor=self.primary_btn_color,
                       darkcolor=self.primary_btn_color)
        
        # ENLARGED Treeview area - increased height and better space utilization
        tree_card = tk.Frame(main_container, bg=self.card_bg)
        tree_card.pack(fill=tk.BOTH, expand=True)
        
        tree_padding = tk.Frame(tree_card, bg=self.card_bg)
        tree_padding.pack(fill=tk.BOTH, expand=True, padx=10, pady=8)
        
        # Create scrollbars
        scroll_y = ttk.Scrollbar(tree_padding)
        scroll_y.pack(side=tk.RIGHT, fill=tk.Y)
        
        scroll_x = ttk.Scrollbar(tree_padding, orient=tk.HORIZONTAL)
        scroll_x.pack(side=tk.BOTTOM, fill=tk.X)
        
        # Configure treeview style with larger row height for better readability
        style.configure('Custom.Treeview', 
                       background=self.tree_bg_even, 
                       foreground=self.text_color,
                       fieldbackground=self.tree_bg_even, 
                       borderwidth=0, 
                       font=self.tree_font,
                       rowheight=32)  # Increased row height for better readability
        style.configure('Custom.Treeview.Heading', 
                       background=self.secondary_btn_color, 
                       foreground=self.text_color,
                       borderwidth=0, 
                       font=self.button_font)
        style.map('Custom.Treeview',
                 background=[('selected', self.primary_btn_color)],
                 foreground=[('selected', 'white')])
        
        # Treeview for files - now taking maximum space
        columns = ('Name', 'Type', 'Size', 'Destination', 'Action')
        self.tree = ttk.Treeview(tree_padding, columns=columns, show='headings',
                                yscrollcommand=scroll_y.set, xscrollcommand=scroll_x.set,
                                style='Custom.Treeview')
        
        # Define headings with clearer labels
        self.tree.heading('Name', text='📄 FILE NAME')
        self.tree.heading('Type', text='📌 TYPE')
        self.tree.heading('Size', text='📊 SIZE')
        self.tree.heading('Destination', text='🎯 DESTINATION FOLDER')
        self.tree.heading('Action', text='⚡ ACTION')
        
        # Optimized column widths for better space usage
        self.tree.column('Name', width=350)
        self.tree.column('Type', width=100)
        self.tree.column('Size', width=100)
        self.tree.column('Destination', width=200)
        self.tree.column('Action', width=100)
        
        self.tree.pack(fill=tk.BOTH, expand=True)
        
        scroll_y.config(command=self.tree.yview)
        scroll_x.config(command=self.tree.xview)
        
        # Status bar with modern design
        self.status_bar = tk.Frame(self.root, bg=self.status_bg, height=35)
        self.status_bar.pack(side=tk.BOTTOM, fill=tk.X)
        
        # Status indicator
        status_indicator = tk.Frame(self.status_bar, bg=self.success_btn_color, width=3)
        status_indicator.pack(side=tk.LEFT, fill=tk.Y)
        
        self.status_label = tk.Label(self.status_bar, text="● Ready to organize files", 
                                    bg=self.status_bg, fg=self.secondary_text,
                                    anchor=tk.W, font=self.body_font, padx=12)
        self.status_label.pack(side=tk.LEFT, fill=tk.X, expand=True)
        
        # Add timestamp to status bar
        self.time_label = tk.Label(self.status_bar, text="", bg=self.status_bg, 
                                  fg=self.secondary_text, font=self.body_font, padx=12)
        self.time_label.pack(side=tk.RIGHT)
        self.update_time()
    
    def update_time(self):
        """Update time in status bar"""
        current_time = datetime.now().strftime("%H:%M:%S")
        self.time_label.config(text=f"🕒 {current_time}")
        self.root.after(1000, self.update_time)
        
    def browse_directory(self):
        directory = filedialog.askdirectory(title="Select Directory to Organize")
        if directory:
            self.source_dir.set(directory)
            self.preview_changes()
    
    def clear_all(self):
        """Clear all items from treeview"""
        for item in self.tree.get_children():
            self.tree.delete(item)
        self.stats_label.config(text="✓ View cleared - Select a directory to preview")
        self.status_label.config(text="● View cleared - Ready for new selection")
    
    def get_file_category(self, filename):
        """Determine file category based on extension and name patterns"""
        file_ext = Path(filename).suffix.lower()
        
        # Check by extension first
        for category, extensions in self.categories.items():
            if file_ext in extensions:
                return category
        
        # Check by name patterns for files without extensions or special cases
        name_lower = Path(filename).stem.lower()
        for category, patterns in self.name_patterns.items():
            for pattern in patterns:
                if pattern.lower() in name_lower:
                    return category
        
        # Check for hidden files or system files
        if filename.startswith('.'):
            return "Hidden Files"
        
        return "Other"
    
    def get_file_size(self, filepath):
        """Get human-readable file size"""
        size = os.path.getsize(filepath)
        for unit in ['B', 'KB', 'MB', 'GB']:
            if size < 1024.0:
                return f"{size:.1f} {unit}"
            size /= 1024.0
        return f"{size:.1f} TB"
    
    def preview_changes(self):
        """Preview what changes will be made without actually moving files"""
        if not self.source_dir.get():
            messagebox.showwarning("No Directory", "Please select a directory first!")
            return
        
        # Clear existing items
        for item in self.tree.get_children():
            self.tree.delete(item)
        
        source_path = Path(self.source_dir.get())
        
        try:
            files = [f for f in source_path.iterdir() if f.is_file() and not f.name.startswith('.')]
            
            if not files:
                self.stats_label.config(text="⚠ No files found in the selected directory")
                self.status_label.config(text="● No files found - Select a different directory")
                return
            
            preview_data = []
            for file_path in files:
                category = self.get_file_category(file_path.name)
                size = self.get_file_size(file_path)
                preview_data.append({
                    'name': file_path.name,
                    'type': file_path.suffix[1:] if file_path.suffix else 'No extension',
                    'size': size,
                    'destination': category,
                    'action': f"→ Move to {category}/"
                })
            
            # Sort by category
            preview_data.sort(key=lambda x: x['destination'])
            
            # Insert into treeview with alternating row colors using tags
            for i, data in enumerate(preview_data):
                tag = 'evenrow' if i % 2 == 0 else 'oddrow'
                self.tree.insert('', 'end', values=(
                    data['name'],
                    data['type'].upper() if data['type'] else 'FILE',
                    data['size'],
                    f"📁 {data['destination']}",
                    data['action']
                ), tags=(tag,))
            
            # Configure row tags
            self.tree.tag_configure('evenrow', background=self.tree_bg_even)
            self.tree.tag_configure('oddrow', background=self.tree_bg_odd)
            
            # Update stats
            category_counts = {}
            for data in preview_data:
                category_counts[data['destination']] = category_counts.get(data['destination'], 0) + 1
            
            stats_text = f"📊 Found {len(preview_data)} files across {len(category_counts)} categories"
            self.stats_label.config(text=stats_text)
            self.status_label.config(text=f"● Preview ready - {len(preview_data)} files ready to organize")
            
        except Exception as e:
            messagebox.showerror("Error", f"Failed to preview: {str(e)}")
    
    def organize_files(self):
        """Actually organize the files"""
        if not self.source_dir.get():
            return
        
        source_path = Path(self.source_dir.get())
        
        # Create category folders if they don't exist
        for category in self.categories.keys():
            category_path = source_path / category
            if not category_path.exists():
                category_path.mkdir(parents=True, exist_ok=True)
        
        # Create Other folder if needed
        other_path = source_path / "Other"
        if not other_path.exists():
            other_path.mkdir(exist_ok=True)
        
        # Create Hidden Files folder
        hidden_path = source_path / "Hidden Files"
        if not hidden_path.exists():
            hidden_path.mkdir(exist_ok=True)
        
        # Move files
        files = [f for f in source_path.iterdir() if f.is_file()]
        moved_count = 0
        skipped_count = 0
        
        for file_path in files:
            try:
                # Handle hidden files
                if file_path.name.startswith('.'):
                    dest_folder = hidden_path
                else:
                    category = self.get_file_category(file_path.name)
                    dest_folder = source_path / category
                
                # Handle duplicate filenames
                dest_path = dest_folder / file_path.name
                if dest_path.exists():
                    name, ext = os.path.splitext(file_path.name)
                    counter = 1
                    while dest_path.exists():
                        new_name = f"{name}_{counter}{ext}"
                        dest_path = dest_folder / new_name
                        counter += 1
                
                shutil.move(str(file_path), str(dest_path))
                moved_count += 1
                
                # Update progress
                progress_text = f"Moving: {file_path.name} → {dest_folder.name}/"
                self.status_label.config(text=f"● {progress_text}")
                self.root.update_idletasks()
                
            except Exception as e:
                print(f"Error moving {file_path.name}: {e}")
                skipped_count += 1
        
        return moved_count, skipped_count
    
    def start_organization(self):
        """Start the organization process in a separate thread"""
        if not self.source_dir.get():
            messagebox.showwarning("No Directory", "Please select a directory first!")
            return
        
        if self.organizing:
            messagebox.showinfo("In Progress", "Organization is already in progress!")
            return
        
        # Confirm with user
        result = messagebox.askyesno(
            "Confirm Organization",
            f"This will organize files in:\n{self.source_dir.get()}\n\n"
            "Files will be moved into category folders.\n\n"
            "Do you want to continue?",
            icon='warning'
        )
        
        if not result:
            return
        
        # Start organization in separate thread
        self.organizing = True
        self.organize_btn.config(state='disabled', text="⏳ BUSY...")
        self.progress.start(10)
        
        thread = threading.Thread(target=self._organization_thread)
        thread.daemon = True
        thread.start()
    
    def _organization_thread(self):
        """Thread function for organization"""
        try:
            moved, skipped = self.organize_files()
            
            # Update UI in main thread
            self.root.after(0, lambda: self._organization_complete(moved, skipped))
        except Exception as e:
            self.root.after(0, lambda: self._organization_error(str(e)))
    
    def _organization_complete(self, moved, skipped):
        """Handle completion of organization"""
        self.progress.stop()
        self.organize_btn.config(state='normal', text="🚀 START")
        self.organizing = False
        
        # Refresh preview
        self.preview_changes()
        
        # Show success message
        messagebox.showinfo(
            "Organization Complete ✨",
            f"Successfully organized {moved} files!\n"
            f"Skipped: {skipped} files\n\n"
            f"Files have been sorted into category folders.\n\n"
            f"Created by Faiz Ahmed"
        )
        
        self.status_label.config(text=f"● Organization complete - {moved} files organized")
    
    def _organization_error(self, error_msg):
        """Handle organization error"""
        self.progress.stop()
        self.organize_btn.config(state='normal', text="🚀 START")
        self.organizing = False
        messagebox.showerror("Error", f"Organization failed: {error_msg}")
        self.status_label.config(text="● Error during organization")
    
    def reset_view(self):
        """Reset the treeview and clear preview"""
        for item in self.tree.get_children():
            self.tree.delete(item)
        self.stats_label.config(text="✓ Ready to organize - Select a directory to preview")
        self.status_label.config(text="● View reset - Ready for new selection")

def main():
    root = tk.Tk()
    app = FileOrganizer(root)
    root.mainloop()

if __name__ == "__main__":
    main()
