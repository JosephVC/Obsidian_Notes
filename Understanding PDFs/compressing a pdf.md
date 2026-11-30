
https://pdf24.tech/how-to-compress-a-pdf-without-losing-quality-complete-2026-guide/

https://dev.to/revisepdf/the-science-behind-pdf-compression-algorithms-3a09

https://opdf.io/blog/pdf-compression-explained


## Why PDFs Get Unnecessarily Large

Several common factors cause PDFs to bloat far beyond what's necessary:

- **High-resolution scans**: Scanning at 600 DPI when 150 DPI is sufficient for screen use produces files 16 times larger.
- **Embedded full fonts**: Including the entire font file (not just the subset of glyphs used) adds unnecessary data. A full Arial Regular font is 350 KB; a subset might be 30 KB.
- **Revision history**: PDFs edited multiple times accumulate incremental updates. Each edit appends new objects without removing old ones.
- **Embedded thumbnails**: Some PDF creators embed full-resolution thumbnail images of every page.
- **Uncompressed metadata**: Large XMP metadata blocks can add significant overhead.
- **Multiple high-res images**: A marketing PDF with dozens of full-resolution photos can easily exceed 100 MB.

## Why Some PDFs Barely Compress

If your PDF shrinks by only 5-10% at maximum compression, it is likely because:

1. **Already compressed images** — JPEG images inside the PDF are already compressed. Re-encoding them gives diminishing returns and introduces generational quality loss.
    
2. **Text-only content** — Pure text PDFs with subsetted fonts are already small. There is little to remove.
    
3. **Pre-optimized output** — Some PDF generators (Adobe Acrobat's "Reduce File Size" feature) already apply most of these techniques.

A PDF can be considered a container format

**Text compression**

- some compression can make text into a rasterized image, so it is no longer select-able
- Text compression using Flate/Deflate
	- Flate compression


- LZW compression


- Run Length Encoding

- Font compression and subsetting



**Image Compression**
- this is often the largest contributor to a PDF size 

- JPEG compression
	- good for complex images with subtle variations 
		- photos
		- realistic images with gradients (?)
	


- JPEG2000
	- more sophisticated than jpeg compression


- JBIG2
	- for black and white images

- 