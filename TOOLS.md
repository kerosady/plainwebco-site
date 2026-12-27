# Tools (macOS only, build with: swiftc name.swift -o name)

## avif.swift

```swift
import Foundation
import ImageIO
// avif <quality> <in>...  writes <in without ext>.avif into the current directory
let a = CommandLine.arguments
for p in a.dropFirst(2) {
  let src = CGImageSourceCreateWithURL(URL(fileURLWithPath: p) as CFURL, nil)!
  let img = CGImageSourceCreateImageAtIndex(src, 0, nil)!
  let out = ((p as NSString).lastPathComponent as NSString).deletingPathExtension + ".avif"
  let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: out) as CFURL, "public.avif" as CFString, 1, nil)!
  CGImageDestinationAddImage(d, img, [kCGImageDestinationLossyCompressionQuality: Double(a[1])!] as CFDictionary)
  print(out, CGImageDestinationFinalize(d))
}
```

## blur.swift

```swift
// usage: swift blur.swift in.jpg out.jpg x0,y0,x1,y1 ...   (pixels from the top-left)
import CoreImage
import Foundation

let args = CommandLine.arguments
let input = CIImage(contentsOf: URL(fileURLWithPath: args[1]))!
let height = input.extent.height
var image = input

for spec in args.dropFirst(3) {
    let v = spec.split(separator: ",").map { CGFloat(Double($0)!) }
    let rect = CGRect(x: v[0], y: height - v[3], width: v[2] - v[0], height: v[3] - v[1])
    // a fifth number gives a soft, feathered blur with no hard-edged blocks
    if v.count == 5 {
        let soft = image.clampedToExtent().applyingFilter("CIGaussianBlur", parameters: ["inputRadius": v[4]])
        let black = CIImage(color: CIColor.black).cropped(to: input.extent)
        let mask = CIImage(color: CIColor.white).cropped(to: rect.insetBy(dx: -v[4] * 0.6, dy: -v[4] * 0.6))
            .composited(over: black).clampedToExtent()
            .applyingFilter("CIGaussianBlur", parameters: ["inputRadius": v[4] * 0.35]).cropped(to: input.extent)
        image = soft.cropped(to: input.extent).applyingFilter("CIBlendWithMask",
            parameters: ["inputBackgroundImage": image, "inputMaskImage": mask])
        continue
    }
    let patch = image
        .clampedToExtent()
        .applyingFilter("CIPixellate", parameters: ["inputScale": 22, "inputCenter": CIVector(x: rect.midX, y: rect.midY)])
        .applyingFilter("CIGaussianBlur", parameters: ["inputRadius": 10])
        .cropped(to: rect)
    image = patch.composited(over: image)
}

let space = CGColorSpace(name: CGColorSpace.sRGB)!
let quality = CIImageRepresentationOption(rawValue: kCGImageDestinationLossyCompressionQuality as String)
try CIContext().writeJPEGRepresentation(of: image.cropped(to: input.extent), to: URL(fileURLWithPath: args[2]),
                                        colorSpace: space, options: [quality: 0.95])
```

## cmp.swift

```swift
import Foundation
import CoreGraphics
import ImageIO
import UniformTypeIdentifiers
let a = CommandLine.arguments
func load(_ p: String, _ i: Int) -> CGImage { CGImageSourceCreateImageAtIndex(CGImageSourceCreateWithURL(URL(fileURLWithPath: p) as CFURL, nil)!, i, nil)! }
let old = load(a[1], 25), new = load(a[2], 0)
let c = CGContext(data: nil, width: 1200, height: 500, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
c.interpolationQuality = .default
c.draw(old.cropping(to: CGRect(x: 220, y: 110, width: 150, height: 125))!, in: CGRect(x: 0, y: 0, width: 600, height: 500))
c.draw(new.cropping(to: CGRect(x: 440, y: 220, width: 300, height: 250))!, in: CGRect(x: 600, y: 0, width: 600, height: 500))
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[3]) as CFURL, UTType.png.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, nil); CGImageDestinationFinalize(d)
```

## cmp2.swift

```swift
import Foundation
import CoreGraphics
import ImageIO
import UniformTypeIdentifiers
let a = CommandLine.arguments
func load(_ p: String) -> CGImage { CGImageSourceCreateImageAtIndex(CGImageSourceCreateWithURL(URL(fileURLWithPath: p) as CFURL, nil)!, 0, nil)! }
let c = CGContext(data: nil, width: 1210, height: 600, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
for (i, p) in [a[1], a[2]].enumerated() {
  c.draw(load(p).cropping(to: CGRect(x: 330, y: 300, width: 300, height: 300))!, in: CGRect(x: i * 610, y: 0, width: 600, height: 600))
}
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[3]) as CFURL, UTType.png.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, nil); CGImageDestinationFinalize(d)
```

## crop.swift

```swift
import Foundation
import CoreGraphics
import ImageIO
// side by side 400x400 crops at (300,100) from the first tile, 2x enlarged
let a = Array(CommandLine.arguments.dropFirst())
let c = CGContext(data: nil, width: 800 * (a.count - 1), height: 800, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
c.interpolationQuality = .none
for (i, p) in a.dropLast().enumerated() {
  let img = CGImageSourceCreateImageAtIndex(CGImageSourceCreateWithURL(URL(fileURLWithPath: p) as CFURL, nil)!, 0, nil)!
  c.draw(img.cropping(to: CGRect(x: 80, y: 150, width: 400, height: 400))!, in: CGRect(x: 800 * i, y: 0, width: 800, height: 800))
}
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a.last!) as CFURL, "public.png" as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, nil); CGImageDestinationFinalize(d)
```

## cut.swift

```swift
import Foundation
import Vision
import CoreImage
import ImageIO
import UniformTypeIdentifiers

let a = CommandLine.arguments
let src = CGImageSourceCreateWithURL(URL(fileURLWithPath: a[1]) as CFURL, nil)!
var img = CGImageSourceCreateImageAtIndex(src, 0, nil)!
if a.count > 6 { img = img.cropping(to: CGRect(x: Int(a[3])!, y: Int(a[4])!, width: Int(a[5])!, height: Int(a[6])!))! }
let handler = VNImageRequestHandler(cgImage: img, options: [:])
let req = VNGenerateForegroundInstanceMaskRequest()
try handler.perform([req])
let res = req.results!.first!
let buf = try res.generateMaskedImage(ofInstances: res.allInstances, from: handler, croppedToInstancesExtent: true)
var ci = CIImage(cvPixelBuffer: buf)
if a.contains("flip") { ci = ci.oriented(.upMirrored) }
let out = CIContext().createCGImage(ci, from: ci.extent)!
let dest = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.png.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(dest, out, nil)
CGImageDestinationFinalize(dest)
print(a[2].split(separator: "/").last!, out.width, out.height, res.allInstances.count)
```

## fetch.swift

```swift
import VideoToolbox
let c = VTSuperResolutionScalerConfiguration(frameWidth: 640, frameHeight: 360, scaleFactor: 4, inputType: .image, usePrecomputedFlow: false, qualityPrioritization: .normal, revision: VTSuperResolutionScalerConfiguration.defaultRevision)!
if c.configurationModelStatus.rawValue != 2 {
  let done = DispatchSemaphore(value: 0)
  c.downloadConfigurationModel { e in if let e { print("error:", e) }; done.signal() }
  while done.wait(timeout: .now() + 15) == .timedOut { print("progress", c.configurationModelPercentageAvailable); fflush(stdout) }
}
print("status", c.configurationModelStatus.rawValue)
```

## flat.swift

```swift
import Foundation
import ImageIO
import CoreGraphics
import UniformTypeIdentifiers
let a = CommandLine.arguments
let img = CGImageSourceCreateImageAtIndex(CGImageSourceCreateWithURL(URL(fileURLWithPath: a[1]) as CFURL, nil)!, 0, nil)!
let c = CGContext(data: nil, width: 1280, height: 720, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
c.setFillColor(CGColor(red: 1, green: 1, blue: 1, alpha: 1)); c.fill(CGRect(x: 0, y: 0, width: 1280, height: 720))
let s = 1000.0 / Double(img.width)
c.interpolationQuality = .high
c.draw(img, in: CGRect(x: 140, y: (720 - Double(img.height) * s) / 2, width: 1000, height: Double(img.height) * s))
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, nil); CGImageDestinationFinalize(d)
```

## frames.swift

```swift
import Foundation
import ImageIO
for p in CommandLine.arguments.dropFirst() {
  if let s = CGImageSourceCreateWithURL(URL(fileURLWithPath: p) as CFURL, nil) {
    let i = CGImageSourceCreateImageAtIndex(s, 0, nil)
    print(URL(fileURLWithPath: p).lastPathComponent, "frames:", CGImageSourceGetCount(s), i?.width ?? 0, "x", i?.height ?? 0)
  }
}
```

## last.swift

```swift
import Foundation
import ImageIO
import CoreGraphics
import UniformTypeIdentifiers
let a = CommandLine.arguments
let s = CGImageSourceCreateWithURL(URL(fileURLWithPath: a[1]) as CFURL, nil)!
let img = CGImageSourceCreateImageAtIndex(s, CGImageSourceGetCount(s) - 1, nil)!
let c = CGContext(data: nil, width: 1280, height: 720, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
c.interpolationQuality = .high
c.draw(img, in: CGRect(x: 0, y: 0, width: 1280, height: 720))
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, nil); CGImageDestinationFinalize(d)
```

## lastv.swift

```swift
import AVFoundation
import ImageIO
let a = CommandLine.arguments
let done = DispatchSemaphore(value: 0)
Task {
  let asset = AVURLAsset(url: URL(fileURLWithPath: a[1]))
  let dur = try await asset.load(.duration).seconds
  let gen = AVAssetImageGenerator(asset: asset)
  gen.requestedTimeToleranceBefore = .zero; gen.requestedTimeToleranceAfter = .zero
  let img = try await gen.image(at: CMTime(value: CMTimeValue(Int(dur * 24) - 1), timescale: 24)).image
  let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, "public.jpeg" as CFString, 1, nil)!
  CGImageDestinationAddImage(d, img, [kCGImageDestinationLossyCompressionQuality: 0.95] as CFDictionary)
  CGImageDestinationFinalize(d)
  done.signal()
}
done.wait()
```

## match.swift

```swift
import Foundation
import CoreGraphics
import ImageIO
func img(_ p: String, _ i: Int) -> CGImage { CGImageSourceCreateImageAtIndex(CGImageSourceCreateWithURL(URL(fileURLWithPath: p) as CFURL, nil)!, i, nil)! }
func sig(_ c: CGImage) -> [Double] {
  var px = [UInt8](repeating: 0, count: 64 * 36)
  let x = CGContext(data: &px, width: 64, height: 36, bitsPerComponent: 8, bytesPerRow: 64, space: CGColorSpaceCreateDeviceGray(), bitmapInfo: 0)!
  x.interpolationQuality = .high
  x.draw(c, in: CGRect(x: 0, y: 0, width: 64, height: 36))
  let m = px.reduce(0.0) { $0 + Double($1) } / Double(px.count)
  return px.map { Double($0) - m }
}
let a = Array(CommandLine.arguments.dropFirst())
let split = a.firstIndex(of: "--")!
let photos = a[(split + 1)...].map { ($0, sig(img($0, 0))) }
for g in a[..<split] {
  let n = CGImageSourceGetCount(CGImageSourceCreateWithURL(URL(fileURLWithPath: g) as CFURL, nil)!)
  for (label, i) in [("first", 0), ("last", n - 1)] {
    let s = sig(img(g, i))
    let best = photos.map { p in (p.0, zip(s, p.1).reduce(0.0) { $0 + abs($1.0 - $1.1) } / Double(s.count)) }.sorted { $0.1 < $1.1 }.prefix(2)
    print((g as NSString).lastPathComponent.suffix(20), label, best.map { "\(($0.0 as NSString).lastPathComponent.suffix(30)) \(String(format: "%.1f", $0.1))" }.joined(separator: " | "))
  }
}
```

## probe.swift

```swift
import VideoToolbox
print("supported", VTSuperResolutionScalerConfiguration.isSupported)
if let c = VTSuperResolutionScalerConfiguration(frameWidth: 640, frameHeight: 360, scaleFactor: 4, inputType: .image, usePrecomputedFlow: false, qualityPrioritization: .normal, revision: VTSuperResolutionScalerConfiguration.defaultRevision) {
  print("status", c.configurationModelStatus.rawValue, "available%", c.configurationModelPercentageAvailable)
} else { print("no config") }
```

## rev.swift

```swift
import AVFoundation
let a = CommandLine.arguments
let asset = AVURLAsset(url: URL(fileURLWithPath: a[1]))
let done = DispatchSemaphore(value: 0)
Task {
  let dur = try await asset.load(.duration).seconds
  let gen = AVAssetImageGenerator(asset: asset)
  gen.requestedTimeToleranceBefore = .zero; gen.requestedTimeToleranceAfter = .zero
  let w = try AVAssetWriter(outputURL: URL(fileURLWithPath: a[2]), fileType: .mp4)
  let inp = AVAssetWriterInput(mediaType: .video, outputSettings: [AVVideoCodecKey: AVVideoCodecType.h264, AVVideoWidthKey: 1280, AVVideoHeightKey: 720, AVVideoCompressionPropertiesKey: [AVVideoAverageBitRateKey: 8_000_000]])
  let ad = AVAssetWriterInputPixelBufferAdaptor(assetWriterInput: inp, sourcePixelBufferAttributes: [kCVPixelBufferPixelFormatTypeKey as String: kCVPixelFormatType_32BGRA])
  w.add(inp); w.startWriting(); w.startSession(atSourceTime: .zero)
  let n = Int(dur * 24)
  for i in 0..<n {
    let img = try await gen.image(at: CMTime(value: CMTimeValue(n - 1 - i), timescale: 24)).image
    var pb: CVPixelBuffer?
    CVPixelBufferCreate(nil, 1280, 720, kCVPixelFormatType_32BGRA, nil, &pb)
    CVPixelBufferLockBaseAddress(pb!, [])
    let c = CGContext(data: CVPixelBufferGetBaseAddress(pb!), width: 1280, height: 720, bitsPerComponent: 8, bytesPerRow: CVPixelBufferGetBytesPerRow(pb!), space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedFirst.rawValue | CGBitmapInfo.byteOrder32Little.rawValue)!
    c.draw(img, in: CGRect(x: 0, y: 0, width: 1280, height: 720))
    CVPixelBufferUnlockBaseAddress(pb!, [])
    while !inp.isReadyForMoreMediaData { try await Task.sleep(nanoseconds: 5_000_000) }
    ad.append(pb!, withPresentationTime: CMTime(value: CMTimeValue(i), timescale: 24))
  }
  inp.markAsFinished(); await w.finishWriting()
  print("status", w.status.rawValue)
  done.signal()
}
done.wait()
```

## sheet.swift

```swift
import Foundation
import ImageIO
import CoreGraphics
import UniformTypeIdentifiers
let a = CommandLine.arguments
let s = CGImageSourceCreateWithURL(URL(fileURLWithPath: a[1]) as CFURL, nil)!
let n = CGImageSourceGetCount(s)
let w = 480, h = 270
let c = CGContext(data: nil, width: w*3, height: h*3, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
for k in 0..<9 {
  let i = k * (n - 1) / 8
  let img = CGImageSourceCreateImageAtIndex(s, i, nil)!
  c.draw(img, in: CGRect(x: (k%3)*w, y: (2 - k/3)*h, width: w, height: h))
}
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, nil); CGImageDestinationFinalize(d)
```

## sprite.swift

```swift
import Foundation
import ImageIO
import CoreGraphics
import UniformTypeIdentifiers
let a = CommandLine.arguments
let s = CGImageSourceCreateWithURL(URL(fileURLWithPath: a[1]) as CFURL, nil)!
let n = CGImageSourceGetCount(s), w = 640, h = 360, cols = 5
let rows = (n + cols - 1) / cols
let c = CGContext(data: nil, width: w*cols, height: h*rows, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
for i in 0..<n { c.draw(CGImageSourceCreateImageAtIndex(s, i, nil)!, in: CGRect(x: (i%cols)*w, y: (rows-1-i/cols)*h, width: w, height: h)) }
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, [kCGImageDestinationLossyCompressionQuality: 0.85] as CFDictionary); CGImageDestinationFinalize(d)
print(n, "frames")
```

## sr.swift

```swift
import Foundation
import VideoToolbox
import CoreImage
import ImageIO
import UniformTypeIdentifiers

// up <gif> <outSheet.jpg> <frameWidth> [singleFrameIndex]
let a = CommandLine.arguments
let outW = Int(a[3])!, outH = outW * 9 / 16
let src = CGImageSourceCreateWithURL(URL(fileURLWithPath: a[1]) as CFURL, nil)!
let count = CGImageSourceGetCount(src)
let ci = CIContext()
let flat = CIContext(options: [.workingColorSpace: NSNull()])
let srgb = CGColorSpace(name: CGColorSpace.sRGB)!

let only0 = a.count > 4
let cfg = VTSuperResolutionScalerConfiguration(frameWidth: 640, frameHeight: 360, scaleFactor: 4, inputType: .image, usePrecomputedFlow: false, qualityPrioritization: .normal, revision: VTSuperResolutionScalerConfiguration.defaultRevision)!
let proc = VTFrameProcessor()
try proc.startSession(configuration: cfg)

func buffer(_ attrs: [String: Any], _ w: Int, _ h: Int) -> CVPixelBuffer {
  var at = attrs
  if let list = at[kCVPixelBufferPixelFormatTypeKey as String] as? [OSType] { if only0 { FileHandle.standardError.write("formats \(list)\n".data(using: .utf8)!) }; at[kCVPixelBufferPixelFormatTypeKey as String] = list.contains(kCVPixelFormatType_420YpCbCr8BiPlanarFullRange) ? kCVPixelFormatType_420YpCbCr8BiPlanarFullRange : list[0] }
  let fmt = (at[kCVPixelBufferPixelFormatTypeKey as String] as? OSType) ?? kCVPixelFormatType_420YpCbCr8BiPlanarFullRange
  var pb: CVPixelBuffer?
  CVPixelBufferCreate(nil, w, h, fmt, at as CFDictionary, &pb)
  return pb!
}

var frames: [CGImage] = []
func stats(_ img: CGImage) -> [(Double, Double)] {
  let w = 160, h = 90
  var px = [UInt8](repeating: 0, count: w * h * 4)
  let c = CGContext(data: &px, width: w, height: h, bitsPerComponent: 8, bytesPerRow: w * 4, space: srgb, bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
  c.draw(img, in: CGRect(x: 0, y: 0, width: w, height: h))
  return (0..<3).map { k in
    var sum = 0.0, sq = 0.0
    for i in 0..<(w * h) { let v = Double(px[i * 4 + k]) / 255; sum += v; sq += v * v }
    let n = Double(w * h), m = sum / n
    return (m, (max(sq / n - m * m, 1e-9)).squareRoot())
  }
}
let only: Int? = a.count > 4 ? Int(a[4]) : nil
for i in 0..<count where only == nil || only == i {
  let cg = CGImageSourceCreateImageAtIndex(src, i, nil)!
  let input = buffer(cfg.sourcePixelBufferAttributes, 640, 360)
  CVBufferSetAttachment(input, kCVImageBufferYCbCrMatrixKey, kCVImageBufferYCbCrMatrix_ITU_R_709_2, .shouldPropagate)
  // soften the GIF's speckle before enlarging
  let clean = CIImage(cgImage: cg).applyingFilter("CINoiseReduction", parameters: ["inputNoiseLevel": 0.025, "inputSharpness": 0.3])
  ci.render(clean, to: input, bounds: CGRect(x: 0, y: 0, width: 640, height: 360), colorSpace: srgb)
  let output = buffer(cfg.destinationPixelBufferAttributes, 2560, 1440)
  CVBufferSetAttachment(output, kCVImageBufferYCbCrMatrixKey, kCVImageBufferYCbCrMatrix_ITU_R_709_2, .shouldPropagate)
  let t = CMTime(value: CMTimeValue(i), timescale: 30)
  let params = VTSuperResolutionScalerParameters(
    sourceFrame: VTFrameProcessorFrame(buffer: input, presentationTimeStamp: t)!,
    previousFrame: nil, previousOutputFrame: nil, opticalFlow: nil, submissionMode: .random,
    destinationFrame: VTFrameProcessorFrame(buffer: output, presentationTimeStamp: t)!)!
  let done = DispatchSemaphore(value: 0)
  var failure: Error?
  proc.process(parameters: params) { _, e in failure = e; done.signal() }
  done.wait()
  if let e = failure { print("failed: \(e)"); exit(1) }
  let big = CIImage(cvPixelBuffer: output).applyingFilter("CILanczosScaleTransform", parameters: ["inputScale": Double(outW) / 2560.0])
    .applyingFilter("CISharpenLuminance", parameters: ["inputSharpness": 0.0])
  let rough = ci.createCGImage(big, from: CGRect(x: 0, y: 0, width: outW, height: outH), format: .RGBA8, colorSpace: srgb)!
  let from = stats(rough), to = stats(cg)
  let g = (0..<3).map { to[$0].1 / from[$0].1 }, b = (0..<3).map { to[$0].0 - from[$0].0 * g[$0] }
  // apply on the encoded values, so the numbers match what was measured
  let raw = CIImage(cgImage: rough, options: [.colorSpace: NSNull()])
  let fixed = raw.applyingFilter("CIColorMatrix", parameters: [
    "inputRVector": CIVector(x: g[0], y: 0, z: 0, w: 0), "inputGVector": CIVector(x: 0, y: g[1], z: 0, w: 0),
    "inputBVector": CIVector(x: 0, y: 0, z: g[2], w: 0), "inputBiasVector": CIVector(x: b[0], y: b[1], z: b[2], w: 0)])
  frames.append(flat.createCGImage(fixed, from: raw.extent, format: .RGBA8, colorSpace: srgb)!)
}

let cols = only == nil ? 5 : 1, rows = (frames.count + cols - 1) / cols
let c = CGContext(data: nil, width: outW * cols, height: outH * rows, bitsPerComponent: 8, bytesPerRow: 0, space: srgb, bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
for (i, f) in frames.enumerated() { c.draw(f, in: CGRect(x: (i % cols) * outW, y: (rows - 1 - i / cols) * outH, width: outW, height: outH)) }
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, [kCGImageDestinationLossyCompressionQuality: 0.82] as CFDictionary)
CGImageDestinationFinalize(d)
print("ok \(frames.count)")
```

## t.swift

```swift
import ImageIO; print((CGImageDestinationCopyTypeIdentifiers() as! [String]).filter { $0.contains("webp") || $0.contains("avif") || $0.contains("avci") })
```

## tw.swift

```swift
import AVFoundation
import CoreGraphics
import ImageIO
// 144 frames building up: video B backwards (96), then video A backwards (48), six to a sheet
let a = CommandLine.arguments
let done = DispatchSemaphore(value: 0)
Task {
  var frames: [CGImage] = []
  for (path, count) in [(a[2], 96), (a[1], 48)] {
    let asset = AVURLAsset(url: URL(fileURLWithPath: path))
    let dur = try await asset.load(.duration).seconds
    let gen = AVAssetImageGenerator(asset: asset)
    gen.requestedTimeToleranceBefore = .zero; gen.requestedTimeToleranceAfter = .zero
    let n = Int(dur * 24)
    for k in 0..<count {
      let i = Int((Double(n - 1) * (1 - Double(k) / Double(count - 1))).rounded())
      frames.append(try await gen.image(at: CMTime(value: CMTimeValue(i), timescale: 24)).image)
    }
  }
  for s in 0..<24 {
    let c = CGContext(data: nil, width: 3840, height: 1440, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpace(name: CGColorSpace.sRGB)!, bitmapInfo: CGImageAlphaInfo.noneSkipLast.rawValue)!
    c.interpolationQuality = .high
    for j in 0..<6 { c.draw(frames[s * 6 + j], in: CGRect(x: (j % 3) * 1280, y: (1 - j / 3) * 720, width: 1280, height: 720)) }
    let img = c.makeImage()!
    for (ext, type, q) in [("avif", "public.avif", 0.6), ("jpg", "public.jpeg", 0.72)] {
      let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: String(format: "%@/tw-%02d.%@", a[3], s, ext)) as CFURL, type as CFString, 1, nil)!
      CGImageDestinationAddImage(d, img, [kCGImageDestinationLossyCompressionQuality: q] as CFDictionary)
      CGImageDestinationFinalize(d)
    }
  }
  print(frames.count)
  done.signal()
}
done.wait()
```

## up.swift

```swift
import Foundation
import VideoToolbox
import CoreImage
import ImageIO
import UniformTypeIdentifiers

// up <gif> <outSheet.jpg> <frameWidth> [singleFrameIndex]
let a = CommandLine.arguments
let outW = Int(a[3])!, outH = outW * 9 / 16
let src = CGImageSourceCreateWithURL(URL(fileURLWithPath: a[1]) as CFURL, nil)!
let count = CGImageSourceGetCount(src)
let ci = CIContext()
let flat = CIContext(options: [.workingColorSpace: NSNull()])
let srgb = CGColorSpace(name: CGColorSpace.sRGB)!

let only0 = a.count > 4
guard VTLowLatencySuperResolutionScalerConfiguration.isSupported else { print("not supported"); exit(1) }
let cfg = VTLowLatencySuperResolutionScalerConfiguration(frameWidth: 640, frameHeight: 360, scaleFactor: 2.0)
let proc = VTFrameProcessor()
try proc.startSession(configuration: cfg)

func buffer(_ attrs: [String: Any], _ w: Int, _ h: Int) -> CVPixelBuffer {
  var at = attrs
  if let list = at[kCVPixelBufferPixelFormatTypeKey as String] as? [OSType] { if only0 { FileHandle.standardError.write("formats \(list)\n".data(using: .utf8)!) }; at[kCVPixelBufferPixelFormatTypeKey as String] = list.contains(kCVPixelFormatType_420YpCbCr8BiPlanarFullRange) ? kCVPixelFormatType_420YpCbCr8BiPlanarFullRange : list[0] }
  let fmt = (at[kCVPixelBufferPixelFormatTypeKey as String] as? OSType) ?? kCVPixelFormatType_420YpCbCr8BiPlanarFullRange
  var pb: CVPixelBuffer?
  CVPixelBufferCreate(nil, w, h, fmt, at as CFDictionary, &pb)
  return pb!
}

var frames: [CGImage] = []
func stats(_ img: CGImage) -> [(Double, Double)] {
  let w = 160, h = 90
  var px = [UInt8](repeating: 0, count: w * h * 4)
  let c = CGContext(data: &px, width: w, height: h, bitsPerComponent: 8, bytesPerRow: w * 4, space: srgb, bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
  c.draw(img, in: CGRect(x: 0, y: 0, width: w, height: h))
  return (0..<3).map { k in
    var sum = 0.0, sq = 0.0
    for i in 0..<(w * h) { let v = Double(px[i * 4 + k]) / 255; sum += v; sq += v * v }
    let n = Double(w * h), m = sum / n
    return (m, (max(sq / n - m * m, 1e-9)).squareRoot())
  }
}
let only: Int? = a.count > 4 ? Int(a[4]) : nil
for i in 0..<count where only == nil || only == i {
  let cg = CGImageSourceCreateImageAtIndex(src, i, nil)!
  let input = buffer(cfg.sourcePixelBufferAttributes, 640, 360)
  CVBufferSetAttachment(input, kCVImageBufferYCbCrMatrixKey, kCVImageBufferYCbCrMatrix_ITU_R_709_2, .shouldPropagate)
  // soften the GIF's speckle before enlarging
  let clean = CIImage(cgImage: cg).applyingFilter("CINoiseReduction", parameters: ["inputNoiseLevel": 0.035, "inputSharpness": 0.2])
  ci.render(clean, to: input, bounds: CGRect(x: 0, y: 0, width: 640, height: 360), colorSpace: srgb)
  let output = buffer(cfg.destinationPixelBufferAttributes, 1280, 720)
  CVBufferSetAttachment(output, kCVImageBufferYCbCrMatrixKey, kCVImageBufferYCbCrMatrix_ITU_R_709_2, .shouldPropagate)
  let t = CMTime(value: CMTimeValue(i), timescale: 30)
  let params = VTLowLatencySuperResolutionScalerParameters(
    sourceFrame: VTFrameProcessorFrame(buffer: input, presentationTimeStamp: t)!,
    destinationFrame: VTFrameProcessorFrame(buffer: output, presentationTimeStamp: t)!)
  let done = DispatchSemaphore(value: 0)
  var failure: Error?
  proc.process(parameters: params) { _, e in failure = e; done.signal() }
  done.wait()
  if let e = failure { print("failed: \(e)"); exit(1) }
  let big = CIImage(cvPixelBuffer: output).applyingFilter("CILanczosScaleTransform", parameters: ["inputScale": Double(outW) / 1280.0])
    .applyingFilter("CISharpenLuminance", parameters: ["inputSharpness": 0.0])
  let rough = ci.createCGImage(big, from: CGRect(x: 0, y: 0, width: outW, height: outH), format: .RGBA8, colorSpace: srgb)!
  let from = stats(rough), to = stats(cg)
  let g = (0..<3).map { to[$0].1 / from[$0].1 }, b = (0..<3).map { to[$0].0 - from[$0].0 * g[$0] }
  // apply on the encoded values, so the numbers match what was measured
  let raw = CIImage(cgImage: rough, options: [.colorSpace: NSNull()])
  let fixed = raw.applyingFilter("CIColorMatrix", parameters: [
    "inputRVector": CIVector(x: g[0], y: 0, z: 0, w: 0), "inputGVector": CIVector(x: 0, y: g[1], z: 0, w: 0),
    "inputBVector": CIVector(x: 0, y: 0, z: g[2], w: 0), "inputBiasVector": CIVector(x: b[0], y: b[1], z: b[2], w: 0)])
  frames.append(flat.createCGImage(fixed, from: raw.extent, format: .RGBA8, colorSpace: srgb)!)
}

let cols = only == nil ? 5 : 1, rows = (frames.count + cols - 1) / cols
let c = CGContext(data: nil, width: outW * cols, height: outH * rows, bitsPerComponent: 8, bytesPerRow: 0, space: srgb, bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
for (i, f) in frames.enumerated() { c.draw(f, in: CGRect(x: (i % cols) * outW, y: (rows - 1 - i / cols) * outH, width: outW, height: outH)) }
let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
CGImageDestinationAddImage(d, c.makeImage()!, [kCGImageDestinationLossyCompressionQuality: 0.82] as CFDictionary)
CGImageDestinationFinalize(d)
print("ok \(frames.count)")
```

## vclip.swift

```swift
import AVFoundation
import CoreGraphics
import ImageIO
import UniformTypeIdentifiers
// vsprite <mp4> <websiteDir>: 60 frames, last to first, as two sheets of 30 in two sizes
let a = CommandLine.arguments
let asset = AVURLAsset(url: URL(fileURLWithPath: a[1]))
let done = DispatchSemaphore(value: 0)
Task {
  let dur = try await asset.load(.duration).seconds
  let gen = AVAssetImageGenerator(asset: asset)
  gen.requestedTimeToleranceBefore = .zero; gen.requestedTimeToleranceAfter = .zero
  let n = Int(dur * 24)
  let count = Int(a[4])!, rows = (count + 4) / 5
  var frames: [CGImage] = []
  for k in 0..<count {
    let i = Int((Double(n - 1) * Double(k) / Double(count - 1)).rounded())
    frames.append(try await gen.image(at: CMTime(value: CMTimeValue(i), timescale: 24)).image)
  }
  for (w, tag) in [(1280, "hd"), (960, "md")] {
    let h = w * 9 / 16
    let c = CGContext(data: nil, width: w * 5, height: h * rows, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpace(name: CGColorSpace.sRGB)!, bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
    c.interpolationQuality = .high
    for j in 0..<count { c.draw(frames[j], in: CGRect(x: (j % 5) * w, y: (rows - 1 - j / 5) * h, width: w, height: h)) }
    let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: "\(a[2])/\(a[3])-\(tag).jpg") as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
    CGImageDestinationAddImage(d, c.makeImage()!, [kCGImageDestinationLossyCompressionQuality: 0.82] as CFDictionary)
    CGImageDestinationFinalize(d)
  }
  done.signal()
}
done.wait()
```

## vfix.swift

```swift
import AVFoundation
import CoreGraphics
import ImageIO
import UniformTypeIdentifiers
// vsprite <mp4> <websiteDir>: 60 frames, last to first, as two sheets of 30 in two sizes
let a = CommandLine.arguments
let asset = AVURLAsset(url: URL(fileURLWithPath: a[1]))
let done = DispatchSemaphore(value: 0)
Task {
  let dur = try await asset.load(.duration).seconds
  let gen = AVAssetImageGenerator(asset: asset)
  gen.requestedTimeToleranceBefore = .zero; gen.requestedTimeToleranceAfter = .zero
  let n = Int(dur * 24)
  let count = Int(a[4])!, rows = (count + 4) / 5
  var frames: [CGImage] = []
  for k in 0..<count {
    let i = Int((Double(n - 1) * Double(k) / Double(count - 1)).rounded())
    frames.append(try await gen.image(at: CMTime(value: CMTimeValue(i), timescale: 24)).image)
  }
  for (w, tag) in [(1280, "hd"), (960, "md")] {
    let h = w * 9 / 16
    let c = CGContext(data: nil, width: w * 5, height: h * rows, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpace(name: CGColorSpace.sRGB)!, bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
    c.interpolationQuality = .high
    for j in 0..<count {
      let r = CGRect(x: (j % 5) * w, y: (rows - 1 - j / 5) * h, width: w, height: h)
      c.draw(frames[j], in: r)
      if a.count > 5 { c.saveGState(); let x = CGFloat(w) * CGFloat(Double(a[5])!); c.clip(to: CGRect(x: r.minX + x, y: r.minY, width: CGFloat(w) - x, height: r.height)); c.draw(frames[0], in: r); c.restoreGState() }
    }
    let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: "\(a[2])/\(a[3])-\(tag).jpg") as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
    CGImageDestinationAddImage(d, c.makeImage()!, [kCGImageDestinationLossyCompressionQuality: 0.82] as CFDictionary)
    CGImageDestinationFinalize(d)
  }
  done.signal()
}
done.wait()
```

## vsheet.swift

```swift
import AVFoundation
import CoreGraphics
import ImageIO
import UniformTypeIdentifiers
let a = CommandLine.arguments
let asset = AVURLAsset(url: URL(fileURLWithPath: a[1]))
let done = DispatchSemaphore(value: 0)
Task {
  let dur = try await asset.load(.duration).seconds
  let tr = try await asset.loadTracks(withMediaType: .video)[0]
  let size = try await tr.load(.naturalSize), fps = try await tr.load(.nominalFrameRate)
  print("size", size, "seconds", dur, "fps", fps)
  let gen = AVAssetImageGenerator(asset: asset)
  gen.requestedTimeToleranceBefore = .zero; gen.requestedTimeToleranceAfter = .zero
  let c = CGContext(data: nil, width: 1440, height: 1080, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpaceCreateDeviceRGB(), bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
  for i in 0..<12 {
    let t = CMTime(seconds: (dur - 0.05) * Double(i) / 11, preferredTimescale: 600)
    let img = try await gen.image(at: t).image
    c.draw(img, in: CGRect(x: (i % 3) * 480, y: (3 - i / 3) * 270, width: 480, height: 270))
  }
  let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: a[2]) as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
  CGImageDestinationAddImage(d, c.makeImage()!, nil); CGImageDestinationFinalize(d)
  done.signal()
}
done.wait()
```

## vsprite.swift

```swift
import AVFoundation
import CoreGraphics
import ImageIO
import UniformTypeIdentifiers
// vsprite <mp4> <websiteDir>: 60 frames, last to first, as two sheets of 30 in two sizes
let a = CommandLine.arguments
let asset = AVURLAsset(url: URL(fileURLWithPath: a[1]))
let done = DispatchSemaphore(value: 0)
Task {
  let dur = try await asset.load(.duration).seconds
  let gen = AVAssetImageGenerator(asset: asset)
  gen.requestedTimeToleranceBefore = .zero; gen.requestedTimeToleranceAfter = .zero
  let n = Int(dur * 24)
  var frames: [CGImage] = []
  for k in 0..<60 {
    let i = Int((Double(n - 1) * (1 - Double(k) / 59)).rounded())
    frames.append(try await gen.image(at: CMTime(value: CMTimeValue(i), timescale: 24)).image)
  }
  for (sheet, name) in ["tower-a", "tower-b"].enumerated() {
    for (w, tag) in [(1280, "hd"), (960, "md")] {
      let h = w * 9 / 16
      let c = CGContext(data: nil, width: w * 5, height: h * 6, bitsPerComponent: 8, bytesPerRow: 0, space: CGColorSpace(name: CGColorSpace.sRGB)!, bitmapInfo: CGImageAlphaInfo.premultipliedLast.rawValue)!
      c.interpolationQuality = .high
      for j in 0..<30 { c.draw(frames[sheet * 30 + j], in: CGRect(x: (j % 5) * w, y: (5 - j / 5) * h, width: w, height: h)) }
      let d = CGImageDestinationCreateWithURL(URL(fileURLWithPath: "\(a[2])/\(name)-\(tag).jpg") as CFURL, UTType.jpeg.identifier as CFString, 1, nil)!
      CGImageDestinationAddImage(d, c.makeImage()!, [kCGImageDestinationLossyCompressionQuality: 0.82] as CFDictionary)
      CGImageDestinationFinalize(d)
    }
  }
  done.signal()
}
done.wait()
```
