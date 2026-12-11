# Umu
Yy
package com.umu;

import java.io.*;
import java.nio.file.*;
import java.util.*;
import java.util.zip.*;

public class UniversalModManager {

    private static final String[] TARGET_DIRS = {
        "staged_mods/fabric",
        "staged_mods/forge_neoforge",
        "staged_mods/bedrock_addons",
        "staged_mods/resource_packs",
        "staged_mods/other"
    };

    public static void main(String[] args) {
        Path inputDir = Paths.get(args.length > 0 ? args[0] : "mods_input");
        try {
            setupDirectories();
            if (!Files.exists(inputDir)) {
                Files.createDirectories(inputDir);
                System.out.println("[UMU] 'mods_input' klasoru olusturuldu. Modlari ve paketleri buraya atip tekrar calistirin.");
                return;
            }
            scanAndSort(inputDir);
            System.out.println("[UMU] Tum modlar ve paketler basariyla siniflandirildi!");
        } catch (IOException e) {
            System.err.println("[UMU HATA] " + e.getMessage());
        }
    }

    private static void setupDirectories() throws IOException {
        for (String dir : TARGET_DIRS) {
            Files.createDirectories(Paths.get(dir));
        }
    }

    private static void scanAndSort(Path inputDir) throws IOException {
        try (DirectoryStream<Path> stream = Files.newDirectoryStream(inputDir)) {
            for (Path file : stream) {
                if (Files.isDirectory(file)) continue;
                String name = file.getFileName().toString().toLowerCase();

                if (name.endsWith(".mcpack") || name.endsWith(".mcaddon") || name.endsWith(".mcworld")) {
                    moveFile(file, "staged_mods/bedrock_addons");
                } else if (name.endsWith(".mrpack")) {
                    unpackModpack(file);
                } else if (name.endsWith(".jar") || name.endsWith(".zip")) {
                    classifyArchive(file);
                } else {
                    moveFile(file, "staged_mods/other");
                }
            }
        }
    }

    private static void classifyArchive(Path archive) {
        String target = "staged_mods/other";
        try (ZipFile zip = new ZipFile(archive.toFile())) {
            if (zip.getEntry("fabric.mod.json") != null || zip.getEntry("quilt.mod.json") != null) {
                target = "staged_mods/fabric";
            } else if (zip.getEntry("META-INF/mods.toml") != null || zip.getEntry("META-INF/neoforge.mods.toml") != null || zip.getEntry("mcmod.info") != null) {
                target = "staged_mods/forge_neoforge";
            } else if (zip.getEntry("manifest.json") != null) {
                target = "staged_mods/bedrock_addons";
            } else if (zip.getEntry("pack.mcmeta") != null) {
                target = "staged_mods/resource_packs";
            }
        } catch (IOException e) {
            System.err.println("[UMU] Arsiv okunamadi: " + archive.getFileName());
        }
        try {
            moveFile(archive, target);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static void unpackModpack(Path mrpack) {
        Path extractDir = Paths.get("staged_mods/extracted_" + mrpack.getFileName().toString().replace(".mrpack", ""));
        try {
            Files.createDirectories(extractDir);
            try (ZipFile zip = new ZipFile(mrpack.toFile())) {
                Enumeration<? extends ZipEntry> entries = zip.entries();
                while (entries.hasMoreElements()) {
                    ZipEntry entry = entries.nextElement();
                    if (!entry.isDirectory() && entry.getName().endsWith(".jar")) {
                        Path out = extractDir.resolve(Paths.get(entry.getName()).getFileName());
                        try (InputStream in = zip.getInputStream(entry)) {
                            Files.copy(in, out, StandardCopyOption.REPLACE_EXISTING);
                        }
                        classifyArchive(out);
                    }
                }
            }
            Files.deleteIfExists(mrpack);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static void moveFile(Path source, String targetDir) throws IOException {
        Path dest = Paths.get(targetDir).resolve(source.getFileName());
        Files.move(source, dest, StandardCopyOption.REPLACE_EXISTING);
        System.out.println("[UMU] Tasindi: " + source.getFileName() + " -> " + targetDir);
    }
}
