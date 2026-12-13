

```dataviewjs
/* ============================================================
   EXPLORATEUR DE NOTES - DATAVIEWJS
   Version avec graphe de cooccurrences vis-network
   ============================================================ */

const root = dv.container;

// Instance vis-network et chargement partagé de la bibliothèque.
let graphNetwork = null;
let visNetworkLoadPromise = null;

/* ============================================================
   ÉTAT
   ============================================================ */

const state = {
    selectedFolder: "src/pokemons",
    selectedImageProperty: "",
    selectedTitleProperty: "title",
    selectedUrlProperty: "link",
    resultsSearch: "",
    sortField: "name",
    sortDirection: "asc",
    valueSort: "count",
    criteria: [],
    statisticsOpen: false,
    graphOpen: false,
    graphSelectedProperties: [],
    graphColorProperty: "",
    graphColorByProperty: "",
	pageSize: 20,
	displayedCount: 20,
};


/* ============================================================
   FICHIERS
   ============================================================ */

const allFiles = app.vault
    .getMarkdownFiles()
    .sort((a, b) =>
        a.path.localeCompare(b.path, "fr")
    );

const frontmatterCache = new Map();
const tagCache = new Map();

for (const file of allFiles) {
    const cache = app.metadataCache.getFileCache(file);

    frontmatterCache.set(file.path, cache?.frontmatter || {});
    tagCache.set(file.path, cache?.tags || []);
}


/* ============================================================
   OUTILS
   ============================================================ */

function escapeHtml(value) {
    return String(value ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
}

function normalize(value) {
    return String(value ?? "")
        .trim()
        .toLowerCase();
}

function displayValue(value) {

    if (value === null || value === undefined) {
        return "";
    }

    if (Array.isArray(value)) {
        return value
            .flatMap(v => flattenValue(v))
            .map(v => displayValue(v))
            .join(", ");
    }

    if (typeof value === "object") {

        if (value.path !== undefined) {
            return String(value.path);
        }

        return JSON.stringify(value);
    }

    return String(value);
}

function flattenValue(value) {

    if (value === null || value === undefined) {
        return [];
    }

    if (Array.isArray(value)) {
        return value.flatMap(v =>
            flattenValue(v)
        );
    }

    if (
        typeof value === "object" &&
        value.path !== undefined
    ) {
        return [value.path];
    }

    return [value];
}


/* ============================================================
   FRONTMATTER
   ============================================================ */

function getFrontmatter(file) {
    return frontmatterCache.get(file.path) || {};
}

function getPropertyValues(file, property) {

    // Tags Obsidian : rassemble les tags YAML et les tags inline (#tag)
    // détectés dans le corps de la note. Le préfixe # est conservé partout.
    if (property === "file.tags") {
        const tags = new Set();
        const addTag = value => {
            const tag = String(value ?? "").trim().replace(/^#+/, "");
            if (tag) tags.add(`#${tag}`);
        };

        for (const entry of (tagCache.get(file.path) || [])) {
            addTag(typeof entry === "string" ? entry : entry?.tag);
        }

        const frontmatterTags = getFrontmatter(file).tags;
        for (const value of flattenValue(frontmatterTags)) addTag(value);

        return Array.from(tags).sort((a, b) => a.localeCompare(b, "fr"));
    }

    // Propriété virtuelle : chemin du dossier de la note dans le coffre.
    // Les notes situées à la racine sont regroupées sous "(racine)".
    if (property === "file.folder") {
        const folder = file.path.split("/").slice(0, -1).join("/");
        return [folder || "(racine)"];
    }

    if (property === "Date de création du fichier") {
        return [new Date(file.stat.ctime).toISOString()];
    }

    if (property === "date de modification du fichier") {
        return [new Date(file.stat.mtime).toISOString()];
    }

    if (!property) {
        return [];
    }

    const fm = getFrontmatter(file);

    if (!(property in fm)) {
        return [];
    }

    return flattenValue(fm[property]);
}

function getResultTitle(file) {

    if (!state.selectedTitleProperty) {
        return file.basename;
    }

    const values =
        getPropertyValues(
            file,
            state.selectedTitleProperty
        );

    const title = values
        .map(value => displayValue(value).trim())
        .filter(Boolean)
        .join(", ");

    return title || file.basename;
}


function getResultUrl(file) {

    if (!state.selectedUrlProperty) {
        return null;
    }

    const values = getPropertyValues(
        file,
        state.selectedUrlProperty
    );

    for (const value of values) {

        const candidate =
            displayValue(value).trim();

        if (!candidate) {
            continue;
        }

        try {
            const url = new URL(candidate);

            if (
                url.protocol === "http:" ||
                url.protocol === "https:"
            ) {
                return url.href;
            }
        } catch (error) {
            // Valeur non URL : on essaie la valeur suivante.
        }
    }

    return null;
}


function hasPropertyValue(file, property) {

    const values =
        getPropertyValues(file, property);

    return values.some(value =>
        String(value ?? "").trim() !== ""
    );
}


/* ============================================================
   DOSSIERS
   ============================================================ */

function getFolders() {

    const folders = new Set([""]);

    for (const file of allFiles) {

        const parts =
            file.path.split("/");

        parts.pop();

        let current = "";

        for (const part of parts) {

            current = current
                ? `${current}/${part}`
                : part;

            folders.add(current);
        }
    }

    return Array.from(folders)
        .sort((a, b) =>
            a.localeCompare(b, "fr")
        );
}

function getFilesForFolder(folder) {

    if (!folder) {
        return allFiles;
    }

    const prefix =
        folder.endsWith("/")
            ? folder
            : folder + "/";

    return allFiles.filter(file =>
        file.path.startsWith(prefix)
    );
}


/* ============================================================
   PROPRIÉTÉS
   ============================================================ */

function getProperties(files = allFiles) {

    const properties = new Set();

    for (const file of files) {

        const fm =
            getFrontmatter(file);

        for (const key of Object.keys(fm)) {
            properties.add(key);
        }
    }

    // Propriété virtuelle Dataview : chemin du dossier de la note.
    properties.add("file.folder");
    properties.add("file.tags");
    properties.add("Date de création du fichier");
    properties.add("date de modification du fichier");

    return Array.from(properties)
        .sort((a, b) =>
            a.localeCompare(b, "fr")
        );
}


/* ============================================================
   CRITÈRES
   ============================================================ */

function createCriterion() {

    return {
        property: "",
        type: "text",

        withValues: [],
        withoutValues: [],

        requireAll: false,
        exactOnly: false,

        min: null,
        max: null,

        isNull: false,
        isNotNull: false
    };
}


/* ============================================================
   DÉTECTION TYPE PROPRIÉTÉ
   ============================================================ */

function detectPropertyType(
    property,
    files
) {

    const values = [];

    for (const file of files) {

        for (
            const value
            of getPropertyValues(
                file,
                property
            )
        ) {

            if (
                value !== null &&
                value !== undefined &&
                String(value).trim() !== ""
            ) {
                values.push(value);
            }
        }
    }

    if (!values.length) {
        return "text";
    }

    const date = values.length > 0 && values.every(value => {
        const text = String(value).trim();
        return /^\d{4}-\d{2}-\d{2}(?:[T\s].*)?$/.test(text)
            && !Number.isNaN(Date.parse(text));
    });

    if (date) return "date";

    const numeric =
        values.every(value => {

            if (
                typeof value === "number"
            ) {
                return true;
            }

            const text =
                String(value).trim();

            return (
                text !== "" &&
                !Number.isNaN(
                    Number(text)
                )
            );
        });

    return numeric
        ? "number"
        : "text";
}


/* ============================================================
   CRITÈRE
   ============================================================ */

function noteMatchesCriterion(
    file,
    criterion
) {

    if (!criterion.property) {
        return true;
    }

    const values =
        getPropertyValues(
            file,
            criterion.property
        );

    const nonEmptyValues =
        values.filter(value =>
            String(value ?? "").trim() !== ""
        );

    const isNull =
        nonEmptyValues.length === 0;

    /* --------------------------------------------------------
       VALEUR NULLE
       -------------------------------------------------------- */

    if (criterion.isNull) {
        return isNull;
    }

    /* --------------------------------------------------------
       VALEUR NON NULLE
       -------------------------------------------------------- */

    if (criterion.isNotNull) {
        return !isNull;
    }

    /*
       Si la propriété est vide et qu'on cherche
       une valeur réelle, elle ne correspond pas.
    */

    if (isNull) {
        return false;
    }


    /* ========================================================
       DATE
       ======================================================== */

    if (criterion.type === "date") {
        const timestamps = nonEmptyValues
            .map(value => Date.parse(String(value)))
            .filter(value => !Number.isNaN(value));

        if (!timestamps.length) return false;

        const min = criterion.min === null || criterion.min === ""
            ? -Infinity : Date.parse(`${criterion.min}T00:00:00`);
        const max = criterion.max === null || criterion.max === ""
            ? Infinity : Date.parse(`${criterion.max}T23:59:59.999`);

        return timestamps.some(timestamp => timestamp >= min && timestamp <= max);
    }

    /* ========================================================
       NUMÉRIQUE
       ========================================================
       */

    if (criterion.type === "number") {

        const numbers =
            nonEmptyValues
                .map(value =>
                    Number(value)
                )
                .filter(value =>
                    !Number.isNaN(value)
                );

        if (!numbers.length) {
            return false;
        }

        const min =
            criterion.min === null ||
            criterion.min === ""
                ? -Infinity
                : Number(criterion.min);

        const max =
            criterion.max === null ||
            criterion.max === ""
                ? Infinity
                : Number(criterion.max);

        /*
           Pour une propriété contenant plusieurs
           nombres, au moins un nombre doit être
           dans l'intervalle.
        */

        return numbers.some(number =>
            number >= min &&
            number <= max
        );
    }


    /* ========================================================
       TEXTE
       ======================================================== */

    const normalizedValues =
        nonEmptyValues.map(value =>
            normalize(
                displayValue(value)
            )
        );

    const withSelected =
        (criterion.withValues || [])
            .map(value =>
                normalize(value)
            );

    const withoutSelected =
        (criterion.withoutValues || [])
            .map(value =>
                normalize(value)
            );

    /* --------------------------------------------------------
       CORRESPONDANCE EXACTE
       --------------------------------------------------------
       En mode exact, l'ensemble des valeurs distinctes de la note
       doit être strictement égal aux valeurs choisies dans AVEC.
       Les valeurs SANS restent explicitement interdites.
    */
    if (criterion.exactOnly) {
        if (withSelected.length === 0) {
            return false;
        }

        const actualValues = new Set(normalizedValues.filter(Boolean));
        const expectedValues = new Set(withSelected.filter(Boolean));

        if (actualValues.size !== expectedValues.size) {
            return false;
        }

        for (const wanted of expectedValues) {
            if (!actualValues.has(wanted)) {
                return false;
            }
        }

        if (withoutSelected.some(wanted => actualValues.has(wanted))) {
            return false;
        }

        return true;
    }


    /* --------------------------------------------------------
       AVEC
       -------------------------------------------------------- */

    if (withSelected.length > 0) {

        let matches;

        if (criterion.requireAll) {

            matches =
                withSelected.every(
                    wanted =>
                        normalizedValues
                            .includes(wanted)
                );

        } else {

            matches =
                withSelected.some(
                    wanted =>
                        normalizedValues
                            .includes(wanted)
                );
        }

        if (!matches) {
            return false;
        }
    }


    /* --------------------------------------------------------
       SANS
       -------------------------------------------------------- */

    if (withoutSelected.length > 0) {

        const forbidden =
            withoutSelected.some(
                wanted =>
                    normalizedValues
                        .includes(wanted)
            );

        if (forbidden) {
            return false;
        }
    }

    return true;
}


/* ============================================================
   FILTRAGE GLOBAL
   ============================================================ */

function fileMatchesAllCriteria(
    file,
    ignoredCriterionIndex = null
) {

    for (
        let i = 0;
        i < state.criteria.length;
        i++
    ) {

        if (
            i === ignoredCriterionIndex
        ) {
            continue;
        }

        if (
            !noteMatchesCriterion(
                file,
                state.criteria[i]
            )
        ) {
            return false;
        }
    }

    return true;
}

function getFilteredFiles() {

    let files =
        getFilesForFolder(
            state.selectedFolder
        );

    return files.filter(file =>
        fileMatchesAllCriteria(file)
    );
}


/* ============================================================
   VALEURS DISPONIBLES
   ============================================================ */

function getAvailableValuesForCriterion(
    criterionIndex,
    property,
    valuesKey = "withValues"
) {

    if (!property) {
        return [];
    }

    const counts = new Map();

    let files = getFilesForFolder(
        state.selectedFolder
    );

    const currentCriterion =
        state.criteria[criterionIndex];

    /*
       Appliquer tous les critères autres que celui
       dont on construit actuellement la liste.
    */
    for (
        let i = 0;
        i < state.criteria.length;
        i++
    ) {

        if (i === criterionIndex) {
            continue;
        }

        files = files.filter(file =>
            noteMatchesCriterion(
                file,
                state.criteria[i]
            )
        );
    }

    /*
       Si "Toutes les valeurs AVEC doivent être présentes"
       est activé, on applique les valeurs Avec déjà choisies.

       Cela permet de recalculer les valeurs restantes dans
       Avec ET dans Sans à partir des notes compatibles.
    */
    if (
        currentCriterion &&
        currentCriterion.requireAll &&
        currentCriterion.withValues &&
        currentCriterion.withValues.length > 0
    ) {

        const valuesToRequire =
            currentCriterion.withValues.map(value =>
                normalize(value)
            );

        files = files.filter(file => {

            const fileValues = new Set(
                getPropertyValues(
                    file,
                    property
                ).map(value =>
                    normalize(displayValue(value))
                )
            );

            return valuesToRequire.every(value =>
                fileValues.has(value)
            );
        });
    }

    for (const file of files) {

        const values = getPropertyValues(
            file,
            property
        );

        const uniqueValues = new Set(
            values
                .map(value =>
                    displayValue(value)
                )
                .filter(value =>
                    value.trim() !== ""
                )
        );

        for (const value of uniqueValues) {

            counts.set(
                value,
                (counts.get(value) || 0) + 1
            );
        }
    }

    let result = Array.from(
        counts.entries()
    );

    if (state.valueSort === "count") {

        result.sort(
            (a, b) =>
                b[1] - a[1] ||
                a[0].localeCompare(
                    b[0],
                    "fr"
                )
        );

    } else {

        result.sort(
            (a, b) =>
                a[0].localeCompare(
                    b[0],
                    "fr"
                )
        );
    }

    return result;
}

/* ============================================================
   IMAGES
   ============================================================ */

function cleanImageReference(value) {

    let result =
        String(value ?? "").trim();

    /*
       ![[image.png]]
    */

    result =
        result.replace(
            /^!\[\[/,
            ""
        );

    /*
       [[image.png]]
    */

    result =
        result.replace(
            /^\[\[/,
            ""
        );

    /*
       ]] final
    */

    result =
        result.replace(
            /\]\]$/,
            ""
        );

    /*
       Alias Obsidian :
       [[image.png|Nom]]
    */

    if (result.includes("|")) {

        result =
            result.split("|")[0];
    }

    /*
       Dimensions éventuelles
    */

    result =
        result.replace(
            /#\d+(x\d+)?$/,
            ""
        );

    return result.trim();
}


function getImagePaths(
    file,
    property
) {

    if (!property) {
        return [];
    }

    const rawValues =
        getPropertyValues(
            file,
            property
        );

    const results = [];

    for (const rawValue of rawValues) {

        const cleaned =
            cleanImageReference(
                rawValue
            );

        if (!cleaned) {
            continue;
        }

        /*
           URL externe
        */

        if (
            /^https?:\/\//i.test(
                cleaned
            )
        ) {

            results.push(cleaned);
            continue;
        }

        /*
           Fichier image du vault
        */

        const pathWithoutQuery =
            cleaned.split("?")[0];

        if (
            /\.(png|jpe?g|gif|webp|svg|avif|bmp|tiff?)$/i
                .test(pathWithoutQuery)
        ) {

            results.push(cleaned);
        }
    }

    return results;
}


function getImageUrl(
    imagePath,
    sourceFile
) {

    const cleaned =
        cleanImageReference(
            imagePath
        );

    if (!cleaned) {
        return null;
    }

    /*
       URL externe
    */

    if (
        /^https?:\/\//i.test(
            cleaned
        )
    ) {
        return cleaned;
    }

    /*
       Résolution par Obsidian
    */

    const linkedFile =
        app.metadataCache
            .getFirstLinkpathDest(
                cleaned,
                sourceFile.path
            );

    if (linkedFile) {

        return app.vault
            .getResourcePath(
                linkedFile
            );
    }

    /*
       Tentative directe
    */

    const directFile =
        app.vault
            .getAbstractFileByPath(
                cleaned
            );

    if (
        directFile &&
        directFile.path
    ) {

        return app.vault
            .getResourcePath(
                directFile
            );
    }

    return null;
}


function renderNoteImage(
    file,
    container
) {

    if (
        !state.selectedImageProperty
    ) {
        return;
    }

    const imagePaths =
        getImagePaths(
            file,
            state.selectedImageProperty
        );

    for (
        const imagePath
        of imagePaths
    ) {

        const url =
            getImageUrl(
                imagePath,
                file
            );

        if (!url) {
            continue;
        }

        const img =
            document.createElement("img");

        img.className =
            "explorer-result-image";

        img.src = url;

        img.alt =
            getResultTitle(file);

        img.loading =
            "lazy";

        img.onerror = () => {
            img.remove();
        };

        const resultUrl = getResultUrl(file);

        if (resultUrl) {
            const imageLink =
                document.createElement("a");

            imageLink.href = resultUrl;
            imageLink.target = "_blank";
            imageLink.rel = "noopener noreferrer";
            imageLink.setAttribute(
                "aria-label",
                `Ouvrir le site web : ${getResultTitle(file)}`
            );

            imageLink.appendChild(img);
            container.appendChild(imageLink);
        } else {
            container.appendChild(img);
        }

        return;
    }
}


/* ============================================================
   STATISTIQUES
   ============================================================ */

function getStatisticFiles(
    property
) {

    let files =
        getFilesForFolder(
            state.selectedFolder
        );

    /*
       On ignore les critères portant
       sur la propriété dont on calcule
       les statistiques.
    */

    for (
        let i = 0;
        i < state.criteria.length;
        i++
    ) {

        const criterion =
            state.criteria[i];

        if (
            criterion.property ===
            property
        ) {
            continue;
        }

        files =
            files.filter(file =>
                noteMatchesCriterion(
                    file,
                    criterion
                )
            );
    }

    return files;
}


function calculateStatistics(
    property
) {

    const files =
        getStatisticFiles(
            property
        );

    const nullFiles = [];
    const nonNullFiles = [];

    /*
       valeur -> Set de fichiers
    */

    const valueFiles =
        new Map();

    for (const file of files) {

        const values =
            getPropertyValues(
                file,
                property
            )
            .map(value =>
                displayValue(value)
            )
            .filter(value =>
                value.trim() !== ""
            );

        const uniqueValues =
            Array.from(
                new Set(values)
            );

        if (
            uniqueValues.length === 0
        ) {

            nullFiles.push(file);

        } else {

            nonNullFiles.push(file);
        }

        for (
            const value
            of uniqueValues
        ) {

            if (
                !valueFiles.has(value)
            ) {

                valueFiles.set(
                    value,
                    new Set()
                );
            }

            valueFiles
                .get(value)
                .add(file);
        }
    }

    const distinctValues =
        Array.from(
            valueFiles.entries()
        )
        .map(
            ([value, filesSet]) => ({
                value,
                count: filesSet.size,
                files:
                    Array.from(
                        filesSet
                    )
            })
        );

    distinctValues.sort(
        (a, b) =>
            b.count - a.count ||
            a.value.localeCompare(
                b.value,
                "fr"
            )
    );

    return {
        files,
        nullFiles,
        nonNullFiles,
        distinctValues
    };
}


/* ============================================================
   LISTE DE NOTES DES STATISTIQUES
   ============================================================ */

function renderStatisticNotes(
    container,
    files,
    property
) {

    container.innerHTML = "";

    if (!files.length) {

        const empty =
            document.createElement("div");

        empty.className =
            "explorer-stat-empty";

        empty.textContent =
            "Aucune note.";

        container.appendChild(
            empty
        );

        return;
    }

    for (const file of files) {

        const row =
            document.createElement("div");

        row.className =
            "explorer-stat-note";

        const name =
            document.createElement("div");

        name.className =
            "explorer-stat-note-name";

        const link =
            document.createElement("a");

        link.href = "#";

        link.textContent =
            getResultTitle(file);

        link.onclick =
            async event => {

                event.preventDefault();

                await app.workspace
                    .getLeaf("tab")
                    .openFile(file);
            };

        name.appendChild(
            link
        );

        const path =
            document.createElement("div");

        path.className =
            "explorer-stat-note-path";

        path.textContent =
            file.path;

        row.appendChild(
            name
        );

        row.appendChild(
            path
        );

        if (property) {

            const values =
                getPropertyValues(
                    file,
                    property
                );

            if (values.length) {

                const valuesDiv =
                    document.createElement(
                        "div"
                    );

                valuesDiv.className =
                    "explorer-stat-note-values";

                valuesDiv.textContent =
                    values
                        .map(displayValue)
                        .join(", ");

                row.appendChild(
                    valuesDiv
                );
            }
        }

        container.appendChild(
            row
        );
    }
}


/* ============================================================
   VALEURS DISTINCTES
   ============================================================ */

function renderDistinctValues(
    container,
    values,
    property
) {

    container.innerHTML = "";

    if (!values.length) {

        const empty =
            document.createElement("div");

        empty.className =
            "explorer-stat-empty";

        empty.textContent =
            "Aucune valeur.";

        container.appendChild(
            empty
        );

        return;
    }

    for (const item of values) {

        const wrapper =
            document.createElement("div");

        wrapper.className =
            "explorer-stat-distinct";

        const button =
            document.createElement("button");

        button.className =
            "explorer-stat-value";

        button.textContent =
            `${item.value} (${item.count})`;

        const details =
            document.createElement("div");

        details.className =
            "explorer-stat-details";

        details.style.display =
            "none";

        button.onclick = () => {

            const visible =
                details.style.display !==
                "none";

            details.style.display =
                visible
                    ? "none"
                    : "block";

            if (!visible) {

                renderStatisticNotes(
                    details,
                    item.files,
                    property
                );
            }
        };

        wrapper.appendChild(
            button
        );

        wrapper.appendChild(
            details
        );

        container.appendChild(
            wrapper
        );
    }
}


/* ============================================================
   AFFICHAGE STATISTIQUES
   ============================================================ */

function renderStatistics(
    container,
    files
) {

    container.innerHTML = "";

    const properties =
        getProperties(files);

    if (!properties.length) {

        const empty =
            document.createElement("div");

        empty.className =
            "explorer-stat-empty";

        empty.textContent =
            "Aucune propriété.";

        container.appendChild(
            empty
        );

        return;
    }

    for (
        const property
        of properties
    ) {

        const stats =
            calculateStatistics(
                property
            );

        const block =
            document.createElement("div");

        block.className =
            "explorer-stat-criterion";

        const title =
            document.createElement("div");

        title.className =
            "explorer-stat-criterion-title";

        title.textContent =
            property;

        block.appendChild(
            title
        );

        const lines =
            document.createElement("div");

        lines.className =
            "explorer-stat-lines";


        /* VALEURS NULLES */

        const nullButton =
            document.createElement(
                "button"
            );

        nullButton.className =
            "explorer-stat-button";

        nullButton.textContent =
            `Valeurs nulles (${stats.nullFiles.length})`;

        const nullDetails =
            document.createElement(
                "div"
            );

        nullDetails.className =
            "explorer-stat-details";

        nullDetails.style.display =
            "none";

        nullButton.onclick = () => {

            const visible =
                nullDetails.style.display !==
                "none";

            nullDetails.style.display =
                visible
                    ? "none"
                    : "block";

            if (!visible) {

                renderStatisticNotes(
                    nullDetails,
                    stats.nullFiles,
                    property
                );
            }
        };

        lines.appendChild(
            nullButton
        );

        lines.appendChild(
            nullDetails
        );


        /* VALEURS NON NULLES */

        const nonNullButton =
            document.createElement(
                "button"
            );

        nonNullButton.className =
            "explorer-stat-button";

        nonNullButton.textContent =
            `Valeurs non nulles (${stats.nonNullFiles.length})`;

        const nonNullDetails =
            document.createElement(
                "div"
            );

        nonNullDetails.className =
            "explorer-stat-details";

        nonNullDetails.style.display =
            "none";

        nonNullButton.onclick = () => {

            const visible =
                nonNullDetails.style.display !==
                "none";

            nonNullDetails.style.display =
                visible
                    ? "none"
                    : "block";

            if (!visible) {

                renderStatisticNotes(
                    nonNullDetails,
                    stats.nonNullFiles,
                    property
                );
            }
        };

        lines.appendChild(
            nonNullButton
        );

        lines.appendChild(
            nonNullDetails
        );


        /* VALEURS DISTINCTES */

        const distinctButton =
            document.createElement(
                "button"
            );

        distinctButton.className =
            "explorer-stat-button";

        distinctButton.textContent =
            `Valeurs distinctes (${stats.distinctValues.length})`;

        const distinctDetails =
            document.createElement(
                "div"
            );

        distinctDetails.className =
            "explorer-stat-details";

        distinctDetails.style.display =
            "none";

        distinctButton.onclick = () => {

            const visible =
                distinctDetails.style.display !==
                "none";

            distinctDetails.style.display =
                visible
                    ? "none"
                    : "block";

            if (!visible) {

                renderDistinctValues(
                    distinctDetails,
                    stats.distinctValues,
                    property
                );
            }
        };

        lines.appendChild(
            distinctButton
        );

        lines.appendChild(
            distinctDetails
        );

        block.appendChild(
            lines
        );

        container.appendChild(
            block
        );
    }
}


/* ============================================================
   AUTOCOMPLÉTION
   ============================================================ */

function renderSelectedValues(
    criterion,
    target,
    valuesKey
) {

    target.innerHTML = "";

    const values =
        criterion[valuesKey] || [];

    for (const value of values) {

        const chip =
            document.createElement(
                "span"
            );

        chip.className =
            "explorer-selected-value";

        chip.textContent =
            value;

        const remove =
            document.createElement(
                "button"
            );

        remove.type =
            "button";

        remove.textContent =
            "×";

        remove.className =
            "explorer-selected-value-remove";

        remove.onclick = () => {

            criterion[valuesKey] =
                criterion[valuesKey]
                    .filter(
                        v => v !== value
                    );

            renderAll();
        };

        chip.appendChild(
            remove
        );

        target.appendChild(
            chip
        );
    }
}


function renderAutocomplete(
    criterionIndex,
    criterion,
    property,
    valuesKey,
    container
) {

    container.innerHTML = "";

    if (!property) {
        return;
    }

    const wrapper =
        document.createElement(
            "div"
        );

    wrapper.className =
        "explorer-autocomplete";

    const input =
        document.createElement(
            "input"
        );

    input.type =
        "text";

    input.className =
        "explorer-autocomplete-input";

    input.placeholder =
        "Rechercher une valeur...";

    const selected =
        document.createElement(
            "div"
        );

    selected.className =
        "explorer-selected-values";

    renderSelectedValues(
        criterion,
        selected,
        valuesKey
    );

    const list =
        document.createElement(
            "div"
        );

    list.className =
        "explorer-autocomplete-list";

    wrapper.appendChild(
        input
    );

    wrapper.appendChild(
        selected
    );

    wrapper.appendChild(
        list
    );

    container.appendChild(
        wrapper
    );


    function refreshList() {

        list.innerHTML = "";

        const query =
            normalize(
                input.value
            );

        const available =
            getAvailableValuesForCriterion(
                criterionIndex,
                property,
                valuesKey
            );

        const selectedValues =
            new Set(
                criterion[valuesKey] || []
            );

        const filtered =
            available.filter(
                ([value]) =>
                    !selectedValues.has(value) &&
                    (
                        !query ||
                        normalize(value)
                            .includes(query)
                    )
            );

        for (
            const [value, count]
            of filtered
        ) {

            const item =
                document.createElement(
                    "div"
                );

            item.className =
                "explorer-autocomplete-item";

            const text =
                document.createElement(
                    "span"
                );

            text.textContent =
                value;

            const countSpan =
                document.createElement(
                    "span"
                );

            countSpan.className =
                "explorer-autocomplete-count";

            countSpan.textContent =
                count;

            item.appendChild(
                text
            );

            item.appendChild(
                countSpan
            );

            item.onclick = () => {

                if (
                    !criterion[valuesKey]
                ) {
                    criterion[valuesKey] =
                        [];
                }

                criterion[valuesKey].push(
                    value
                );

                renderAll();
            };

            list.appendChild(
                item
            );
        }
    }

    input.addEventListener(
        "input",
        refreshList
    );

    input.addEventListener(
        "focus",
        refreshList
    );
}


/* ============================================================
   CRITÈRES - AFFICHAGE
   ============================================================ */

function renderCriteria(container) {

    container.innerHTML = "";

    if (!state.criteria.length) {

        const empty =
            document.createElement(
                "div"
            );

        empty.className =
            "explorer-empty";

        empty.textContent =
            "Aucun critère.";

        container.appendChild(
            empty
        );

        return;
    }

    state.criteria.forEach(
        (criterion, index) => {

            const block =
                document.createElement(
                    "div"
                );

            block.className =
                "explorer-criterion";

            const header =
                document.createElement(
                    "div"
                );

            header.className =
                "explorer-criterion-header";

            const title =
                document.createElement(
                    "strong"
                );

            title.textContent =
                `Critère ${index + 1}`;

            header.appendChild(
                title
            );

            const remove =
                document.createElement(
                    "button"
                );

            remove.textContent =
                "Supprimer";

            remove.onclick = () => {

                state.criteria.splice(
                    index,
                    1
                );

                renderAll();
            };

            header.appendChild(
                remove
            );

            block.appendChild(
                header
            );


            const body =
                document.createElement(
                    "div"
                );

            body.className =
                "explorer-criterion-body";


            /* PROPRIÉTÉ */

            const propertyLabel =
                document.createElement(
                    "label"
                );

            propertyLabel.textContent =
                "Propriété";

            const propertySelect =
                document.createElement(
                    "select"
                );

            const emptyOption =
                document.createElement(
                    "option"
                );

            emptyOption.value =
                "";

            emptyOption.textContent =
                "Choisir une propriété";

            propertySelect.appendChild(
                emptyOption
            );

            const properties =
                getProperties(
                    getFilesForFolder(
                        state.selectedFolder
                    )
                );

            for (
                const property
                of properties
            ) {

                const option =
                    document.createElement(
                        "option"
                    );

                option.value =
                    property;

                option.textContent =
                    property;

                option.selected =
                    criterion.property ===
                    property;

                propertySelect.appendChild(
                    option
                );
            }

            propertySelect.onchange =
                () => {

                    criterion.property =
                        propertySelect.value;

                    criterion.type =
                        detectPropertyType(
                            criterion.property,
                            getFilesForFolder(
                                state.selectedFolder
                            )
                        );

                    criterion.withValues =
                        [];

                    criterion.withoutValues =
                        [];

                    criterion.min =
                        null;

                    criterion.max =
                        null;

                    criterion.isNull =
                        false;

                    criterion.isNotNull =
                        false;

                    renderAll();
                };


            body.appendChild(
                propertyLabel
            );

            body.appendChild(
                propertySelect
            );


            /* =================================================
               NULL / NON NULL
               ================================================= */

            if (criterion.property) {

                const nullContainer =
                    document.createElement(
                        "div"
                    );

                nullContainer.className =
                    "explorer-null-options";


                /* NULLE */

                const nullLabel =
                    document.createElement(
                        "label"
                    );

                nullLabel.className =
                    "explorer-check-label";

                const nullCheckbox =
                    document.createElement(
                        "input"
                    );

                nullCheckbox.type =
                    "checkbox";

                nullCheckbox.checked =
                    criterion.isNull;

                nullCheckbox.onchange =
                    () => {

                        criterion.isNull =
                            nullCheckbox.checked;

                        if (
                            criterion.isNull
                        ) {

                            criterion.isNotNull =
                                false;
                        }

                        renderAll();
                    };

                const nullText =
                    document.createElement(
                        "span"
                    );

                nullText.textContent =
                    "Valeur nulle uniquement";

                nullLabel.appendChild(
                    nullCheckbox
                );

                nullLabel.appendChild(
                    nullText
                );


                /* NON NULLE */

                const notNullLabel =
                    document.createElement(
                        "label"
                    );

                notNullLabel.className =
                    "explorer-check-label";

                const notNullCheckbox =
                    document.createElement(
                        "input"
                    );

                notNullCheckbox.type =
                    "checkbox";

                notNullCheckbox.checked =
                    criterion.isNotNull;

                notNullCheckbox.onchange =
                    () => {

                        criterion.isNotNull =
                            notNullCheckbox.checked;

                        if (
                            criterion.isNotNull
                        ) {

                            criterion.isNull =
                                false;
                        }

                        renderAll();
                    };

                const notNullText =
                    document.createElement(
                        "span"
                    );

                notNullText.textContent =
                    "Valeur non nulle uniquement";

                notNullLabel.appendChild(
                    notNullCheckbox
                );

                notNullLabel.appendChild(
                    notNullText
                );

                nullContainer.appendChild(
                    nullLabel
                );

                nullContainer.appendChild(
                    notNullLabel
                );

                body.appendChild(
                    nullContainer
                );


                /*
                   Les critères Avec/Sans ou le
                   numérique ne sont utiles que
                   si on ne force pas null/non-null.
                */

                if (
                    !criterion.isNull &&
                    !criterion.isNotNull
                ) {

                    if (criterion.type === "number") {
                        renderNumericCriterion(body, criterion, index);
                    } else if (criterion.type === "date") {
                        renderDateCriterion(body, criterion);
                    } else {
                        renderTextCriterion(body, index, criterion);
                    }
                }
            }


            block.appendChild(
                body
            );

            container.appendChild(
                block
            );
        }
    );
}


/* ============================================================
   CRITÈRE TEXTE
   ============================================================ */

function renderTextCriterion(
    container,
    criterionIndex,
    criterion
) {

    const forms =
        document.createElement(
            "div"
        );

    forms.className =
        "explorer-text-forms";


    /* AVEC */

    const withForm =
        document.createElement(
            "div"
        );

    withForm.className =
        "explorer-value-form";

    const withTitle =
        document.createElement(
            "div"
        );

    withTitle.className =
        "explorer-value-form-title";

    withTitle.textContent =
        "Avec";

    withForm.appendChild(
        withTitle
    );

    const withAutocomplete =
        document.createElement(
            "div"
        );

    renderAutocomplete(
        criterionIndex,
        criterion,
        criterion.property,
        "withValues",
        withAutocomplete
    );

    withForm.appendChild(
        withAutocomplete
    );


    /* TOUTES LES VALEURS */

    const allWrapper =
        document.createElement(
            "label"
        );

    allWrapper.className =
        "explorer-with-all";

    const checkbox =
        document.createElement(
            "input"
        );

    checkbox.type =
        "checkbox";

    checkbox.checked =
        criterion.requireAll;

    checkbox.onchange = () => {

        criterion.requireAll =
            checkbox.checked;

        renderAll();
    };

    const text =
        document.createElement(
            "span"
        );

    text.textContent =
        "Toutes les valeurs AVEC doivent être présentes";

    allWrapper.appendChild(
        checkbox
    );

    allWrapper.appendChild(
        text
    );

    withForm.appendChild(
        allWrapper
    );

    /* CORRESPONDANCE EXACTE */
    const exactWrapper = document.createElement("label");
    exactWrapper.className = "explorer-with-all";

    const exactCheckbox = document.createElement("input");
    exactCheckbox.type = "checkbox";
    exactCheckbox.checked = Boolean(criterion.exactOnly);
    exactCheckbox.onchange = () => {
        criterion.exactOnly = exactCheckbox.checked;
        renderAll();
    };

    const exactText = document.createElement("span");
    exactText.textContent = "Correspondance exacte : aucune autre valeur autorisée";
    exactText.title = "La note doit contenir exactement toutes les valeurs AVEC sélectionnées, et aucune autre. Les valeurs SANS restent exclues.";

    exactWrapper.appendChild(exactCheckbox);
    exactWrapper.appendChild(exactText);
    withForm.appendChild(exactWrapper);


    /* SANS */

    const withoutForm =
        document.createElement(
            "div"
        );

    withoutForm.className =
        "explorer-value-form";

    const withoutTitle =
        document.createElement(
            "div"
        );

    withoutTitle.className =
        "explorer-value-form-title";

    withoutTitle.textContent =
        "Sans";

    withoutForm.appendChild(
        withoutTitle
    );

    const withoutAutocomplete =
        document.createElement(
            "div"
        );

    renderAutocomplete(
        criterionIndex,
        criterion,
        criterion.property,
        "withoutValues",
        withoutAutocomplete
    );

    withoutForm.appendChild(
        withoutAutocomplete
    );


    forms.appendChild(
        withForm
    );

    forms.appendChild(
        withoutForm
    );

    container.appendChild(
        forms
    );
}


/* ============================================================
   CRITÈRE DATE - DOUBLE DATE PICKER
   ============================================================ */

function getDateBoundsForCriterion(criterion) {
    let files = getFilesForFolder(state.selectedFolder);

    const criterionIndex = state.criteria.indexOf(criterion);
    files = files.filter(file =>
        fileMatchesAllCriteria(file, criterionIndex)
    );

    const timestamps = files
        .flatMap(file => getPropertyValues(file, criterion.property))
        .map(value => Date.parse(String(value)))
        .filter(value => !Number.isNaN(value));

    if (!timestamps.length) return { min: null, max: null };

    return {
        min: new Date(Math.min(...timestamps)).toISOString().slice(0, 10),
        max: new Date(Math.max(...timestamps)).toISOString().slice(0, 10)
    };
}

function renderDateCriterion(container, criterion) {
    const wrapper = document.createElement("div");
    wrapper.className = "explorer-date-forms";

    const bounds = getDateBoundsForCriterion(criterion);
    if (!criterion.min && bounds.min) criterion.min = bounds.min;
    if (!criterion.max && bounds.max) criterion.max = bounds.max;

    const fromLabel = document.createElement("label");
    fromLabel.textContent = "Date de début";
    const from = document.createElement("input");
    from.type = "date";
    from.value = criterion.min || "";
    from.onchange = () => { criterion.min = from.value || null; renderAll(); };
    fromLabel.appendChild(from);

    const toLabel = document.createElement("label");
    toLabel.textContent = "Date de fin";
    const to = document.createElement("input");
    to.type = "date";
    to.value = criterion.max || "";
    to.onchange = () => { criterion.max = to.value || null; renderAll(); };
    toLabel.appendChild(to);

    wrapper.appendChild(fromLabel);
    wrapper.appendChild(toLabel);
    container.appendChild(wrapper);
}


/* ============================================================
   CRITÈRE NUMÉRIQUE AVEC SLIDER
   ============================================================ */

function renderNumericCriterion(
    container,
    criterion,
    criterionIndex = null
) {

    let files =
        getFilesForFolder(
            state.selectedFolder
        );

    for (let i = 0; i < state.criteria.length; i++) {
        if (i === criterionIndex) continue;
        files = files.filter(file =>
            noteMatchesCriterion(file, state.criteria[i])
        );
    }

    const numbers = [];

    for (const file of files) {

        for (
            const value
            of getPropertyValues(
                file,
                criterion.property
            )
        ) {

            const number =
                Number(value);

            if (
                !Number.isNaN(number)
            ) {

                numbers.push(number);
            }
        }
    }

    if (!numbers.length) {
        return;
    }

    const dataMin =
        Math.min(...numbers);

    const dataMax =
        Math.max(...numbers);

    /*
       Valeurs actuelles
    */

    let min =
        criterion.min === null ||
        criterion.min === ""
            ? dataMin
            : Number(criterion.min);

    let max =
        criterion.max === null ||
        criterion.max === ""
            ? dataMax
            : Number(criterion.max);

    /*
       Sécurité
    */

    min =
        Math.max(
            dataMin,
            Math.min(
                min,
                dataMax
            )
        );

    max =
        Math.max(
            dataMin,
            Math.min(
                max,
                dataMax
            )
        );

    if (min > max) {
        min = max;
    }


    const numeric =
        document.createElement(
            "div"
        );

    numeric.className =
        "explorer-numeric";


    const title =
        document.createElement(
            "div"
        );

    title.className =
        "explorer-numeric-title";

    title.textContent =
        "Intervalle de valeurs";

    numeric.appendChild(
        title
    );


    const rangeContainer =
        document.createElement(
            "div"
        );

    rangeContainer.className =
        "explorer-range-container";


    /* --------------------------------------------------------
       MINIMUM
       -------------------------------------------------------- */

    const minGroup =
        document.createElement(
            "div"
        );

    minGroup.className =
        "explorer-range-group";

    const minLabel =
        document.createElement(
            "label"
        );

    minLabel.textContent =
        "Minimum";

    const minSlider =
        document.createElement(
            "input"
        );

    minSlider.type =
        "range";

    minSlider.min =
        dataMin;

    minSlider.max =
        dataMax;

    minSlider.step =
        "any";

    minSlider.value =
        min;

    const minValue =
        document.createElement(
            "span"
        );

    minValue.className =
        "explorer-range-value";

    minValue.textContent =
        min;

    minSlider.oninput = () => {

        let value =
            Number(
                minSlider.value
            );

        if (value > max) {
            value = max;
            minSlider.value =
                value;
        }

        criterion.min =
            value;

        minValue.textContent =
            value;

        renderResultsOnly();
    };

    minGroup.appendChild(
        minLabel
    );

    minGroup.appendChild(
        minSlider
    );

    minGroup.appendChild(
        minValue
    );


    /* --------------------------------------------------------
       MAXIMUM
       -------------------------------------------------------- */

    const maxGroup =
        document.createElement(
            "div"
        );

    maxGroup.className =
        "explorer-range-group";

    const maxLabel =
        document.createElement(
            "label"
        );

    maxLabel.textContent =
        "Maximum";

    const maxSlider =
        document.createElement(
            "input"
        );

    maxSlider.type =
        "range";

    maxSlider.min =
        dataMin;

    maxSlider.max =
        dataMax;

    maxSlider.step =
        "any";

    maxSlider.value =
        max;

    const maxValue =
        document.createElement(
            "span"
        );

    maxValue.className =
        "explorer-range-value";

    maxValue.textContent =
        max;

    maxSlider.oninput = () => {

        let value =
            Number(
                maxSlider.value
            );

        if (value < min) {
            value = min;
            maxSlider.value =
                value;
        }

        criterion.max =
            value;

        maxValue.textContent =
            value;

        renderResultsOnly();
    };

    maxGroup.appendChild(
        maxLabel
    );

    maxGroup.appendChild(
        maxSlider
    );

    maxGroup.appendChild(
        maxValue
    );


    rangeContainer.appendChild(
        minGroup
    );

    rangeContainer.appendChild(
        maxGroup
    );

    numeric.appendChild(
        rangeContainer
    );


    /* VALEURS NUMÉRIQUES */

    const manual =
        document.createElement(
            "div"
        );

    manual.className =
        "explorer-numeric-manual";


    const minInput =
        document.createElement(
            "input"
        );

    minInput.type =
        "number";

    minInput.step =
        "any";

    minInput.value =
        min;

    minInput.title =
        "Minimum";


    const maxInput =
        document.createElement(
            "input"
        );

    maxInput.type =
        "number";

    maxInput.step =
        "any";

    maxInput.value =
        max;

    maxInput.title =
        "Maximum";


    minInput.oninput = () => {

        let value =
            Number(
                minInput.value
            );

        if (
            Number.isNaN(value)
        ) {
            return;
        }

        value =
            Math.max(
                dataMin,
                Math.min(
                    value,
                    max
                )
            );

        criterion.min =
            value;

        minSlider.value =
            value;

        minValue.textContent =
            value;

        renderResultsOnly();
    };


    maxInput.oninput = () => {

        let value =
            Number(
                maxInput.value
            );

        if (
            Number.isNaN(value)
        ) {
            return;
        }

        value =
            Math.max(
                min,
                Math.min(
                    value,
                    dataMax
                )
            );

        criterion.max =
            value;

        maxSlider.value =
            value;

        maxValue.textContent =
            value;

        renderResultsOnly();
    };


    manual.appendChild(
        minInput
    );

    manual.appendChild(
        document.createTextNode(
            " → "
        )
    );

    manual.appendChild(
        maxInput
    );

    numeric.appendChild(
        manual
    );

    container.appendChild(
        numeric
    );
}


/* ============================================================
   EXPORT DES CRITÈRES VERS OBSIDIAN BASES
   ============================================================ */

function baseString(value) {
    // Les chaînes JSON sont également des chaînes YAML valides.
    return JSON.stringify(String(value ?? ""));
}

function getBasePropertyReference(property) {
    if (property === "file.folder") return "file.folder";
    if (property === "file.tags") return "file.tags";
    if (property === "Date de création du fichier") return "file.ctime";
    if (property === "date de modification du fichier") return "file.mtime";

    // Bases attend les identifiants de propriétés dans les colonnes sous la
    // forme note.nomPourLesClésSimples. La notation entre crochets reste
    // nécessaire pour les noms contenant des espaces ou caractères spéciaux.
    const name = String(property ?? "");
    if (/^[A-Za-z_$][A-Za-z0-9_$]*$/.test(name)) {
        return `note.${name}`;
    }
    return `note[${baseString(name)}]`;
}

function buildBaseCriterionExpression(criterion) {
    if (!criterion?.property) return null;

    const property = criterion.property;
    const ref = getBasePropertyReference(property);
    const isFileProperty = [
        "file.folder",
        "file.tags",
        "Date de création du fichier",
        "date de modification du fichier"
    ].includes(property);
    const hasPropertyExpression = isFileProperty
        ? `${ref}.isEmpty()`
        : `!file.hasProperty(${baseString(property)}) || ${ref}.isEmpty()`;

    if (criterion.isNull) {
        if (property === "file.folder") return "false";
        return `(${hasPropertyExpression})`;
    }

    if (criterion.isNotNull) {
        if (property === "file.folder") return "true";
        return `!(${hasPropertyExpression})`;
    }

    const withValues = (criterion.withValues || []).filter(value =>
        String(value ?? "").trim() !== ""
    );
    const withoutValues = (criterion.withoutValues || []).filter(value =>
        String(value ?? "").trim() !== ""
    );

    const expressions = [];

    // Dans l'explorateur, la racine est représentée par "(racine)" alors
    // que Bases représente ce même emplacement par une chaîne vide.
    if (property === "file.folder") {
        const folderExpression = value => `file.folder == ${baseString(value === "(racine)" ? "" : value)}`;
        if (withValues.length) {
            const folderChecks = withValues.map(folderExpression);
            expressions.push(criterion.exactOnly
                ? `(${folderChecks.join(" || ")})`
                : (criterion.requireAll
                    ? folderChecks.join(" && ")
                    : `(${folderChecks.join(" || ")})`));
        } else if (criterion.exactOnly) {
            return "false";
        }
        if (withoutValues.length) {
            expressions.push(withoutValues.map(value =>
                `file.folder != ${baseString(value === "(racine)" ? "" : value)}`
            ).join(" && "));
        }
        return expressions.length
            ? (expressions.length === 1 ? expressions[0] : `(${expressions.join(" && ")})`)
            : null;
    }

    if (criterion.type === "number" || criterion.type === "date") {
        const minSet = criterion.min !== null && criterion.min !== "";
        const maxSet = criterion.max !== null && criterion.max !== "";
        const lower = minSet
            ? (criterion.type === "date" ? `date(${baseString(`${criterion.min} 00:00:00`)})` : String(Number(criterion.min)))
            : null;
        const upper = maxSet
            ? (criterion.type === "date" ? `date(${baseString(`${criterion.max} 23:59:59`)})` : String(Number(criterion.max)))
            : null;

        if (minSet || maxSet) {
            const checks = [];
            if (lower !== null) checks.push(`value >= ${lower}`);
            if (upper !== null) checks.push(`value <= ${upper}`);
            expressions.push(`list(${ref}).filter(${checks.join(" && ")}).length > 0`);
        } else if (criterion.type === "number") {
            expressions.push(`!${ref}.isEmpty()`);
        } else {
            expressions.push(`!${ref}.isEmpty()`);
        }

        return expressions[0];
    }

    if (criterion.exactOnly) {
        if (!withValues.length) return "false";
        const args = withValues.map(baseString).join(", ");
        // Le nombre d'éléments doit être identique et toutes les valeurs
        // sélectionnées doivent être présentes : aucune valeur supplémentaire.
        expressions.push(`list(${ref}).length == ${withValues.length}`);
        expressions.push(`list(${ref}).containsAll(${args})`);
    } else if (withValues.length) {
        const args = withValues.map(baseString).join(", ");
        expressions.push(
            criterion.requireAll
                ? `list(${ref}).containsAll(${args})`
                : `list(${ref}).containsAny(${args})`
        );
    }

    if (withoutValues.length) {
        const args = withoutValues.map(baseString).join(", ");
        expressions.push(`!list(${ref}).containsAny(${args})`);
    }

    // L'explorateur ignore toujours les notes où la propriété est vide,
    // même lorsqu'on ne définit que des valeurs à exclure.
    expressions.unshift(`!${ref}.isEmpty()`);

    return expressions.length === 1
        ? expressions[0]
        : `(${expressions.join(" && ")})`;
}

function buildBaseSortProperty() {
    switch (state.sortField) {
        case "name": return "file.name";
        case "path": return "file.path";
        case "created": return "file.ctime";
        case "modified": return "file.mtime";
        default: return getBasePropertyReference(state.sortField);
    }
}

function buildObsidianBaseContent(baseName) {
    const filters = [];

    // Le sélecteur Dossier de l'explorateur restreint aussi les résultats.
    if (state.selectedFolder) {
        filters.push(`file.inFolder(${baseString(state.selectedFolder)})`);
    }

    for (const criterion of state.criteria) {
        const expression = buildBaseCriterionExpression(criterion);
        if (expression) filters.push(expression);
    }

    // L'ordre des critères est conservé. Les autres propriétés du coffre
    // sont ensuite ajoutées dans l'ordre alphabétique.
    const criterionProperties = [];
    for (const criterion of state.criteria) {
        if (criterion.property && !criterionProperties.includes(criterion.property)) {
            criterionProperties.push(criterion.property);
        }
    }

    const allPropertyNames = getProperties(allFiles);
    const remainingProperties = allPropertyNames
        .filter(property => !criterionProperties.includes(property))
        .sort((a, b) => a.localeCompare(b, "fr"));

    const orderedProperties = [
        ...criterionProperties.map(getBasePropertyReference),
        ...remainingProperties.map(getBasePropertyReference)
    ];

    // Ajout des propriétés natives du fichier qui ne figurent pas dans
    // les propriétés YAML de getProperties().
    for (const fileProperty of ["file.name", "file.path"]) {
        if (!orderedProperties.includes(fileProperty)) orderedProperties.push(fileProperty);
    }

    const sortProperty = buildBaseSortProperty();
    const sortDirection = state.sortDirection === "asc" ? "ASC" : "DESC";

    const lines = [];
    if (filters.length === 1) {
        lines.push(`filters: ${baseString(filters[0])}`);
    } else if (filters.length > 1) {
        lines.push("filters:", "  and:");
        for (const filter of filters) lines.push(`    - ${baseString(filter)}`);
    }

    lines.push("", "views:", `  - type: table`, `    name: ${baseString(baseName)}`);
    lines.push("    order:");
    for (const property of orderedProperties) lines.push(`      - ${baseString(property)}`);
    lines.push("    sort:", `      - property: ${baseString(sortProperty)}`, `        direction: ${sortDirection}`);

    return lines.join("\n") + "\n";
}

async function createBaseFromCurrentCriteria(requestedName) {
    const baseName = String(requestedName ?? "").trim().replace(/\.base$/i, "");
    if (!baseName) {
        new Notice("Le nom du fichier ne peut pas être vide.");
        return;
    }

    if (/[\\/]/.test(baseName)) {
        new Notice("Le nom ne doit pas contenir de / ou \\\\ : la Base sera créée à la racine du coffre.");
        return;
    }

    const filePath = `${baseName}.base`;
    if (app.vault.getAbstractFileByPath(filePath)) {
        new Notice(`Le fichier « ${filePath} » existe déjà. Choisis un autre nom.`);
        return;
    }

    try {
        const content = buildObsidianBaseContent(baseName);
        const createdFile = await app.vault.create(filePath, content);
        new Notice(`Base créée : ${filePath}`);
        await app.workspace.getLeaf("tab").openFile(createdFile);
    } catch (error) {
        console.error("Erreur lors de la création de la Base :", error);
        new Notice(`Impossible de créer la Base : ${error.message || error}`);
    }
}


/* ============================================================
   DUPLICATION DE L'EXPLORATEUR AVEC SA CONFIGURATION
   ============================================================ */

function getExplorerInitialConfig() {
    // Réglages utiles et critères : on exclut les états temporaires d'affichage.
    return {
        selectedFolder: state.selectedFolder,
        selectedImageProperty: state.selectedImageProperty,
        selectedTitleProperty: state.selectedTitleProperty,
        selectedUrlProperty: state.selectedUrlProperty,
        sortField: state.sortField,
        sortDirection: state.sortDirection,
        valueSort: state.valueSort,
        criteria: JSON.parse(JSON.stringify(state.criteria)),
        graphSelectedProperties: [...state.graphSelectedProperties],
        graphColorProperty: state.graphColorProperty,
        graphColorByProperty: state.graphColorByProperty,
        pageSize: state.pageSize
    };
}

function injectExplorerInitialConfig(noteContent, config) {
    const startMarker = "// EXPLORER_INITIAL_CONFIG_START";
    const endMarker = "// EXPLORER_INITIAL_CONFIG_END";
    const configBlock = `${startMarker}\nObject.assign(state, ${JSON.stringify(config, null, 4)});\n${endMarker}`;

    /*
       Rechercher les marqueurs comme des lignes de commentaire autonomes.
       Une recherche simple trouverait d'abord les chaînes startMarker/endMarker
       dans cette fonction et corromprait le JavaScript de la page dupliquée.
    */
    const startLine = `\n${startMarker}\n`;
    const endLine = `\n${endMarker}`;
    const existingStartLine = noteContent.indexOf(startLine);

    // Une copie peut elle-même être dupliquée : remplacer l'ancienne config.
    if (existingStartLine !== -1) {
        const blockStart = existingStartLine + 1;
        const existingEndLine = noteContent.indexOf(endLine, blockStart);
        if (existingEndLine === -1) {
            throw new Error("Le bloc de configuration initiale existant est incomplet.");
        }
        const blockEnd = existingEndLine + endLine.length;
        return noteContent.slice(0, blockStart)
            + configBlock
            + noteContent.slice(blockEnd);
    }

    const stateStart = noteContent.indexOf("const state = {");
    if (stateStart === -1) {
        throw new Error("Impossible de trouver l'état de l'explorateur dans cette note.");
    }
    const stateEnd = noteContent.indexOf("\n};", stateStart);
    if (stateEnd === -1) {
        throw new Error("Impossible de trouver la fin de la configuration de l'explorateur.");
    }
    const insertionPoint = stateEnd + "\n};".length;
    return noteContent.slice(0, insertionPoint)
        + "\n\n"
        + configBlock
        + noteContent.slice(insertionPoint);
}

async function duplicateExplorerWithCriteria(requestedName) {
    const noteName = String(requestedName ?? "").trim().replace(/\.md$/i, "");
    if (!noteName) {
        new Notice("Le nom de la page ne peut pas être vide.");
        return;
    }
    if (/[\\/]/.test(noteName)) {
        new Notice("Le nom ne doit pas contenir de / ou \\: la copie sera créée à la racine du coffre.");
        return;
    }

    const filePath = `${noteName}.md`;
    if (app.vault.getAbstractFileByPath(filePath)) {
        new Notice(`Le fichier « ${filePath} » existe déjà. Choisis un autre nom.`);
        return;
    }

    try {
        // Dataview peut ne pas exposer dv.current() dans certains contextes
        // de rendu. On essaie aussi le fichier actif d'Obsidian.
        const dataviewPath = dv.current()?.file?.path;
        const activePath = app.workspace.getActiveFile()?.path;
        const candidatePaths = [...new Set([dataviewPath, activePath].filter(Boolean))];
        const sourceFile = candidatePaths
            .map(path => app.vault.getAbstractFileByPath(path))
            .find(file => file && file.extension === "md");

        if (!sourceFile) {
            console.error("Duplication : aucun fichier source Markdown trouvé.", {
                dataviewPath,
                activePath,
                candidatePaths
            });
            throw new Error("Impossible de retrouver la note contenant l'explorateur. Vérifie que la note qui contient le bloc DataviewJS est bien ouverte et active.");
        }

        const sourceContent = await app.vault.read(sourceFile);
        const duplicatedContent = injectExplorerInitialConfig(sourceContent, getExplorerInitialConfig());
        const createdFile = await app.vault.create(filePath, duplicatedContent);
        new Notice(`Explorateur dupliqué : ${filePath}`);
        await app.workspace.getLeaf("tab").openFile(createdFile);
    } catch (error) {
        console.error("Erreur lors de la duplication de l'explorateur :", error);
        new Notice(`Impossible de dupliquer l'explorateur : ${error.message || error}`);
    }
}


/* ============================================================
   TRI
   ============================================================ */

function sortFiles(files) {

    const result = [...files];

    result.sort((a, b) => {

        let va;
        let vb;

        switch (state.sortField) {
            case "path":
                va = a.path; vb = b.path; break;
            case "created":
                va = a.stat.ctime; vb = b.stat.ctime; break;
            case "modified":
                va = a.stat.mtime; vb = b.stat.mtime; break;
            case "name":
                va = a.basename; vb = b.basename; break;
            default:
                va = getFrontmatter(a)[state.sortField];
                vb = getFrontmatter(b)[state.sortField];
                break;
        }

        const aEmpty = va === null || va === undefined || displayValue(va).trim() === "";
        const bEmpty = vb === null || vb === undefined || displayValue(vb).trim() === "";
        if (aEmpty && bEmpty) return 0;
        if (aEmpty) return 1;
        if (bEmpty) return -1;

        const aText = displayValue(va);
        const bText = displayValue(vb);
        const aNumber = Number(aText);
        const bNumber = Number(bText);
        const bothNumeric = !Number.isNaN(aNumber) && !Number.isNaN(bNumber);

        const comparison = bothNumeric
            ? aNumber - bNumber
            : aText.localeCompare(bText, "fr", { numeric: true, sensitivity: "base" });

        return state.sortDirection === "asc" ? comparison : -comparison;
    });

    return result;
}

/* ============================================================
   RENDU DES RÉSULTATS UNIQUEMENT
   ============================================================ */

async function renderResultsOnly() {

    const results =
        root.querySelector(
            ".explorer-results-list"
        );

    if (!results) {
        return;
    }

    const files =
        getFilteredFiles();

    await renderResults(
        results,
        files
    );
}


/* ============================================================
   RÉSULTATS
   ============================================================ */


async function renderResults(container, files) {

    container.innerHTML = "";

    const query = normalize(state.resultsSearch);
    const matchingFiles = query
        ? files.filter(file => normalize(getResultTitle(file)).includes(query))
        : [...files];

    /* PARAMÈTRES DE PAGINATION */
	
	const paginationSettings = document.createElement("div");
	
	paginationSettings.className = "explorer-pagination-settings";
	
	const label = document.createElement("label");
	
	label.textContent = "Notes par affichage : ";
	
	const select = document.createElement("select");
	
	const options = [10, 20, 50, 100, "Toutes"];
	
	for (const option of options) {
	
	    const opt = document.createElement("option");
	
	    opt.value = option === "Toutes" ? "all" : option;
	    opt.textContent = option;
	
	    if (
	        state.pageSize === option ||
	        (option === "Toutes" && state.pageSize === "all")
	    ) {
	        opt.selected = true;
	    }
	
	    select.appendChild(opt);
	}
	
	select.onchange = () => {
	
	    state.pageSize =
	        select.value === "all"
	            ? "all"
	            : Number(select.value);
	
	    state.displayedCount =
	        state.pageSize === "all"
	            ? matchingFiles.length
	            : state.pageSize;
	
	    renderResults(container, files);
	};
	
	label.appendChild(select);
	
	paginationSettings.appendChild(label);
	
	container.appendChild(paginationSettings);

    /* PAGINATION */

    const pageSize = state.pageSize || 20;

    if (!state.displayedCount) {
        state.displayedCount = pageSize;
    }

    const filteredSorted = sortFiles(matchingFiles);
    const totalResults = filteredSorted.length;

    const visibleFiles = filteredSorted.slice(
        0,
        state.displayedCount
    );

    /* COMPTEUR */

    const count = document.createElement("div");

    count.className = "explorer-result-count";

    count.textContent =
        `${visibleFiles.length} note(s) affichée(s) sur ${totalResults}`;

    container.appendChild(count);


    /* RÉSULTATS */

    for (const file of visibleFiles) {

        const result = document.createElement("div");

        result.className = "explorer-result";


        /* IMAGE */

        if (state.selectedImageProperty) {

            const imageContainer =
                document.createElement("div");

            imageContainer.className =
                "explorer-result-image-container";

            renderNoteImage(file, imageContainer);

            result.appendChild(imageContainer);
        }


        /* CONTENU */

        const content = document.createElement("div");

        content.className = "explorer-result-content";


        const title = document.createElement("div");

        title.className = "explorer-result-title";

        const resultUrl = getResultUrl(file);

        if (resultUrl) {

            const titleLink =
                document.createElement("a");

            titleLink.href = resultUrl;
            titleLink.target = "_blank";
            titleLink.rel = "noopener noreferrer";
            titleLink.textContent = getResultTitle(file);

            title.appendChild(titleLink);

        } else {

            title.textContent = getResultTitle(file);
        }

        content.appendChild(title);


        const path = document.createElement("div");

        path.className = "explorer-result-path";
        path.textContent = file.path;

        content.appendChild(path);


        const dates = document.createElement("div");

        dates.className = "explorer-result-dates";

        dates.textContent =
            `Créée : ${new Date(file.stat.ctime).toLocaleString("fr-FR")} · ` +
            `Modifiée : ${new Date(file.stat.mtime).toLocaleString("fr-FR")}`;

        content.appendChild(dates);


		/* ACTIONS */
		
		const actions = document.createElement("div");
		
		actions.className = "explorer-result-actions";
		
		
		/* BOUTON OUVRIR LA NOTE */
		
		const openButton = document.createElement("button");
		
		openButton.textContent = "Ouvrir la note";
		
		openButton.onclick = async () => {
		
		    await app.workspace
		        .getLeaf("tab")
		        .openFile(file);
		};
		
		actions.appendChild(openButton);
		
		
		/* BOUTON AFFICHER LE CONTENU */
		
		const contentButton = document.createElement("button");
		
		contentButton.textContent = "Afficher le contenu";
		
		actions.appendChild(contentButton);
		
		content.appendChild(actions);


        /* DÉTAILS */

        const details = document.createElement("div");

        details.className = "explorer-result-details";
        details.style.display = "none";


        contentButton.onclick = async () => {

            const visible =
                details.style.display !== "none";

            details.style.display =
                visible ? "none" : "block";

            if (visible || details.dataset.loaded) {
                return;
            }

            details.dataset.loaded = "true";


            /* PROPRIÉTÉS */

            const fmTitle = document.createElement("h4");

            fmTitle.textContent = "Propriétés";

            details.appendChild(fmTitle);

            const fm = getFrontmatter(file);

            // Tags de la note : tags du frontmatter ET tags #inline du contenu.
            const noteTags = getPropertyValues(file, "file.tags");
            if (noteTags.length) {
                const tagProperty = document.createElement("div");
                tagProperty.className = "explorer-property";
                const tagName = document.createElement("strong");
                tagName.className = "explorer-property-name";
                tagName.textContent = "Tags de la note";
                const tagValues = document.createElement("span");
                tagValues.className = "explorer-property-value";
                tagValues.textContent = noteTags.join(", ");
                tagProperty.appendChild(tagName);
                tagProperty.appendChild(tagValues);
                details.appendChild(tagProperty);
            }

            for (const [key, value] of Object.entries(fm)) {

                const property = document.createElement("div");

                property.className = "explorer-property";

                const name = document.createElement("strong");

                name.className = "explorer-property-name";
                name.textContent = key;

                const val = document.createElement("span");

                val.className = "explorer-property-value";
                val.textContent = displayValue(value);

                property.appendChild(name);
                property.appendChild(val);

                details.appendChild(property);
            }


            /* MARKDOWN */

            const mdTitle = document.createElement("h4");

            mdTitle.textContent = "Markdown";

            details.appendChild(mdTitle);

            const markdown = document.createElement("div");

            markdown.className = "explorer-markdown";

            details.appendChild(markdown);

            const body = await app.vault.read(file);

            const markdownBody = body.replace(
                /^---\s*\n[\s\S]*?\n---\s*\n?/,
                ""
            );


            if (
                typeof MarkdownRenderer !== "undefined" &&
                typeof Component !== "undefined"
            ) {

                try {

                    await MarkdownRenderer.render(
                        app,
                        markdownBody,
                        markdown,
                        file.path,
                        new Component()
                    );

                } catch (error) {

                    const pre = document.createElement("pre");

                    pre.textContent = markdownBody;

                    markdown.appendChild(pre);
                }

            } else {

                const pre = document.createElement("pre");

                pre.textContent = markdownBody;

                markdown.appendChild(pre);
            }
        };


        content.appendChild(details);

        result.appendChild(content);

        container.appendChild(result);
    }


    /* BOUTON SUIVANTS */

    if (visibleFiles.length < totalResults) {

        const pagination = document.createElement("div");

        pagination.className = "explorer-pagination";

        const nextButton = document.createElement("button");

        nextButton.textContent =
            `Afficher les ${Math.min(pageSize, totalResults - visibleFiles.length)} suivants`;

        nextButton.onclick = () => {

            state.displayedCount += pageSize;

            renderResults(container, files);
        };

        pagination.appendChild(nextButton);

        container.appendChild(pagination);
    }
}


/* ============================================================
   GRAPHE DE COOCCURRENCES - VIS-NETWORK
   ============================================================ */

const graphPropertyStyles = [
    { symbol: "●", shape: "dot", color: "#4e9bd8" },
    { symbol: "◆", shape: "diamond", color: "#d58b43" },
    { symbol: "■", shape: "square", color: "#59a879" },
    { symbol: "▲", shape: "triangle", color: "#bd6c9d" },
    { symbol: "★", shape: "star", color: "#9b83d5" },
    { symbol: "⬢", shape: "hexagon", color: "#c2a442" }
];

function getMultiValueProperties(files) {

    const properties = new Set();

    for (const file of files) {
        const fm = getFrontmatter(file);

        for (const property of Object.keys(fm)) {
            properties.add(property);
        }
    }

    // Propriétés virtuelles utilisables dans le graphe, même sans YAML.
    properties.add("file.folder");
    properties.add("file.tags");

    return Array.from(properties).sort((a, b) =>
        a.localeCompare(b, "fr")
    );
}

function loadVisNetwork() {

    if (window.vis?.Network && window.vis?.DataSet) {
        return Promise.resolve(window.vis);
    }

    if (visNetworkLoadPromise) {
        return visNetworkLoadPromise;
    }

    visNetworkLoadPromise = new Promise((resolve, reject) => {
        const script = document.createElement("script");
        script.src = "https://cdn.jsdelivr.net/npm/vis-network@9.1.9/standalone/umd/vis-network.min.js";
        script.async = true;
        script.dataset.explorerVisNetwork = "true";

        script.onload = () => {
            if (window.vis?.Network && window.vis?.DataSet) {
                resolve(window.vis);
            } else {
                visNetworkLoadPromise = null;
                reject(new Error("La bibliothèque vis-network a été chargée, mais son API est introuvable."));
            }
        };

        script.onerror = () => {
            visNetworkLoadPromise = null;
            reject(new Error("Impossible de charger vis-network depuis le CDN."));
        };

        document.head.appendChild(script);
    });

    return visNetworkLoadPromise;
}

const graphValueColors = [
    "#4e79a7", "#f28e2b", "#59a14f", "#e15759",
    "#b07aa1", "#76b7b2", "#edc948", "#af7aa1",
    "#ff9da7", "#9c755f", "#bab0ab", "#6b6ecf"
];

function buildCooccurrenceData(
    files,
    properties,
    maxNodes = 100,
    colorProperty = "",
    colorByProperty = ""
) {

    const graphTextColor =
        getComputedStyle(root).getPropertyValue("--text-normal").trim() || "#333333";

    const nodesById = new Map();
    const edgeCounts = new Map();
    const propertyIndexes = new Map();

    properties.forEach((property, index) => {
        propertyIndexes.set(property, index);
    });

    for (const file of files) {
        const noteNodeIds = new Set();

        for (const property of properties) {
            const values = Array.from(new Set(
                getPropertyValues(file, property)
                    .map(value => displayValue(value).trim())
                    .filter(Boolean)
            ));

            for (const value of values) {
                const id = JSON.stringify([property, normalize(value)]);
                const style = graphPropertyStyles[
                    propertyIndexes.get(property) % graphPropertyStyles.length
                ];

                if (!nodesById.has(id)) {
                    nodesById.set(id, {
                        id,
                        label: `${style.symbol} ${value}`,
                        value,
                        property,
                        count: 0,
                        files: new Set(),
                        shape: style.shape,
                        color: {
                            background: style.color,
                            border: style.color,
                            highlight: {
                                background: style.color,
                                border: graphTextColor
                            },
                            hover: {
                                background: style.color,
                                border: graphTextColor
                            }
                        }
                    });
                }

                nodesById.get(id).files.add(file.path);
                noteNodeIds.add(id);
            }
        }

        // Toutes les paires de valeurs présentes dans cette note sont reliées,
        // y compris les paires provenant de propriétés différentes.
        const ids = Array.from(noteNodeIds);
        

		// Toutes les paires de valeurs présentes dans cette note sont reliées,
		// y compris les paires provenant de propriétés différentes.
		for (let i = 0; i < ids.length; i++) {
		    for (let j = i + 1; j < ids.length; j++) {
		        const from = ids[i] < ids[j] ? ids[i] : ids[j];
		        const to = ids[i] < ids[j] ? ids[j] : ids[i];
		        const key = JSON.stringify([from, to]);
		        edgeCounts.set(key, (edgeCounts.get(key) || 0) + 1);
		    }
		}

        
		// Calcul des cooccurrences avec toutes les propriétés sélectionnées.
		// Chaque valeur est identifiée par son couple propriété + valeur.
		for (const id of ids) {
		
		    const node = nodesById.get(id);
		
		    if (!node.cooccurrences) {
		        node.cooccurrences = new Map();
		    }
		
		    for (const otherId of ids) {
		
		        if (otherId === id) continue;
		
		        const otherNode = nodesById.get(otherId);
		
		        // Identifiant unique : propriété + valeur.
		        const cooccurrenceKey = JSON.stringify([
		            otherNode.property,
		            normalize(otherNode.value)
		        ]);
		
		        if (!node.cooccurrences.has(cooccurrenceKey)) {
		            node.cooccurrences.set(cooccurrenceKey, {
		                property: otherNode.property,
		                value: otherNode.value,
		                files: new Set()
		            });
		        }
		
		        // Une note ne compte qu'une fois pour chaque valeur.
		        node.cooccurrences
		            .get(cooccurrenceKey)
		            .files.add(file.path);
		    }
		}
    }

    const sortedNodes = Array.from(nodesById.values())
        .map(node => ({ ...node, count: node.files.size }))
        .sort((a, b) => b.count - a.count || a.value.localeCompare(b.value, "fr"));

    const visibleNodes = sortedNodes.slice(0, maxNodes);
    const visibleIds = new Set(visibleNodes.map(node => node.id));
    const maxNodeCount = Math.max(1, ...visibleNodes.map(node => node.count));

    // Détermine la valeur dominante de la seconde propriété pour chaque
    // sommet de la propriété de référence. Une note ne compte qu'une fois
    // par valeur, même si le frontmatter contient des doublons.
    const colorCountsByNode = new Map();
    if (colorProperty && colorByProperty && colorProperty !== colorByProperty) {
        for (const node of visibleNodes) {
            if (node.property !== colorProperty) continue;

            const counts = new Map();
            for (const file of files) {
                if (!node.files.has(file.path)) continue;

                const values = new Set(
                    getPropertyValues(file, colorByProperty)
                        .map(value => displayValue(value).trim())
                        .filter(Boolean)
                );

                for (const value of values) {
                    const key = normalize(value);
                    if (!counts.has(key)) counts.set(key, { value, count: 0 });
                    counts.get(key).count += 1;
                }
            }

            const ranked = Array.from(counts.values()).sort((a, b) =>
                b.count - a.count || a.value.localeCompare(b.value, "fr")
            );

            if (ranked.length) {
                colorCountsByNode.set(node.id, ranked[0]);
            }
        }
    }

    // Une couleur stable est attribuée à chaque valeur distincte du critère
    // de coloration, dans l'ordre alphabétique.
    const colorValues = Array.from(new Set(
        Array.from(colorCountsByNode.values()).map(item => item.value)
    )).sort((a, b) => a.localeCompare(b, "fr"));
    const colorByValue = new Map(colorValues.map((value, index) => [
        normalize(value), graphValueColors[index % graphValueColors.length]
    ]));
    const colorLegend = colorValues.map(value => ({
        value,
        color: colorByValue.get(normalize(value))
    }));
	const nodes = visibleNodes.map(node => {
	
	    // Regroupement des cooccurrences par propriété.
	    const cooccurrenceByProperty = new Map();
	
	    for (const item of (node.cooccurrences || new Map()).values()) {
	
	        if (!cooccurrenceByProperty.has(item.property)) {
	            cooccurrenceByProperty.set(item.property, []);
	        }
	
	        cooccurrenceByProperty.get(item.property).push({
	            value: item.value,
	            count: item.files.size
	        });
	    }
	
	    // Construction du texte de l'infobulle.
	    const cooccurrenceLines = Array.from(
	        cooccurrenceByProperty.entries()
	    )
	        .sort((a, b) =>
	            a[0].localeCompare(b[0], "fr")
	        )
	        .map(([property, values]) => {
	
	            const valueLines = values
	                .sort((a, b) =>
	                    b.count - a.count ||
	                    a.value.localeCompare(b.value, "fr")
	                )
	                .map(item =>
	                    `  ${item.value} : ${item.count} note(s)`
	                );
	
	            return `${property} :\n${valueLines.join("\n")}`;
	        });
	
	    const cooccurrenceText = cooccurrenceLines.length
	        ? `\n\nAutres valeurs présentes dans les mêmes notes :\n\n${cooccurrenceLines.join("\n\n")}`
	        : "\n\nAucune autre valeur associée.";
	
        const dominantColorValue = colorCountsByNode.get(node.id);
        const nodeColor = dominantColorValue
            ? colorByValue.get(normalize(dominantColorValue.value))
            : null;
        const displayColor = nodeColor
            ? {
                background: nodeColor,
                border: nodeColor,
                highlight: { background: nodeColor, border: graphTextColor },
                hover: { background: nodeColor, border: graphTextColor }
            }
            : node.color;

	    return {
	        id: node.id,
	        label: node.label,
	
	        // Informations utilisées lors d'un clic pour alimenter les critères.
	        property: node.property,
	        graphValue: node.value,
	
	        title:
	            `${node.property}\n` +
	            `${node.value}\n` +
	            `Présent dans ${node.count} note(s)` +
                (dominantColorValue
                    ? `\nCouleur selon ${colorByProperty} : ${dominantColorValue.value} (${dominantColorValue.count} note(s))`
                    : "") +
	            cooccurrenceText +
	            `\n\nCliquer pour ajouter cette valeur aux critères`,
	
	        value: node.count,
	        shape: node.shape,
	        color: displayColor,
	        borderWidth: 2,
	        font: {
	            color: graphTextColor,
	            size: 13
	        }
	    };

	});


    const edges = [];
    for (const [key, count] of edgeCounts.entries()) {
        const [from, to] = JSON.parse(key);
        if (!visibleIds.has(from) || !visibleIds.has(to)) continue;

        edges.push({
            id: key,
            from,
            to,
            value: count,
            title: `${count} note(s) en commun`,
            color: { color: "rgba(130, 130, 130, 0.48)", highlight: "#888888", hover: "#888888" },
            scaling: { min: 1, max: 8 }
        });
    }

    return {
        nodes,
        edges,
        totalNodes: sortedNodes.length,
        totalEdges: edgeCounts.size,
        maxNodeCount,
        colorLegend
    };
}

/*
   Ajoute la valeur du sommet cliqué au critère « Avec » de sa propriété.
   Si aucun critère n'existe pour cette propriété, il est créé.
*/
function addGraphNodeToCriteria(node) {

    if (!node?.property || node.graphValue === undefined || node.graphValue === null) {
        return;
    }

    const value = displayValue(node.graphValue).trim();
    if (!value) return;

    // Réutiliser le premier critère existant pour cette propriété.
    let criterion = state.criteria.find(item =>
        item.property === node.property
    );

    if (!criterion) {
        criterion = createCriterion();
        criterion.property = node.property;
        criterion.type = "text";
        state.criteria.push(criterion);
    }

    // Le graphe sélectionne une valeur exacte : utiliser le formulaire textuel.
    criterion.type = "text";
    criterion.min = null;
    criterion.max = null;
    criterion.isNull = false;
    criterion.isNotNull = false;

    if (!Array.isArray(criterion.withValues)) {
        criterion.withValues = [];
    }

    const normalizedValue = normalize(value);
    const alreadySelected = criterion.withValues.some(existing =>
        normalize(displayValue(existing)) === normalizedValue
    );

    if (!alreadySelected) {
        criterion.withValues.push(value);
    }

    renderAll();
}


function renderGraphLegend(container, properties, colorLegend = [], colorProperty = "", colorByProperty = "") {

    const legend = document.createElement("div");
    legend.className = "explorer-graph-legend";

    properties.forEach((property, index) => {
        const style = graphPropertyStyles[index % graphPropertyStyles.length];
        const item = document.createElement("span");
        item.className = "explorer-graph-legend-item";

        const symbol = document.createElement("span");
        symbol.className = "explorer-graph-legend-symbol";
        symbol.style.color = style.color;
        symbol.textContent = style.symbol;

        const label = document.createElement("span");
        label.textContent = property;

        item.append(symbol, label);
        legend.appendChild(item);
    });

    container.appendChild(legend);

    if (colorProperty && colorByProperty && colorLegend.length) {
        const colorLegendTitle = document.createElement("div");
        colorLegendTitle.className = "explorer-graph-info";
        colorLegendTitle.textContent = `Couleur des sommets « ${colorProperty} » selon « ${colorByProperty} » :`;
        container.appendChild(colorLegendTitle);

        const valuesLegend = document.createElement("div");
        valuesLegend.className = "explorer-graph-legend";

        colorLegend.forEach(item => {
            const entry = document.createElement("span");
            entry.className = "explorer-graph-legend-item";

            const swatch = document.createElement("span");
            swatch.className = "explorer-graph-legend-symbol";
            swatch.style.color = item.color;
            swatch.textContent = "●";

            const label = document.createElement("span");
            label.textContent = item.value;

            entry.append(swatch, label);
            valuesLegend.appendChild(entry);
        });

        container.appendChild(valuesLegend);
    }
}

async function renderCooccurrenceNetwork(
    container, files, properties, colorProperty = "", colorByProperty = ""
) {

    if (graphNetwork) {
        graphNetwork.destroy();
        graphNetwork = null;
    }

    container.innerHTML = "";

    if (!properties.length) {
        const empty = document.createElement("div");
        empty.className = "explorer-stat-empty";
        empty.textContent = "Sélectionne au moins une propriété pour construire le graphe.";
        container.appendChild(empty);
        return;
    }

    const loading = document.createElement("div");
    loading.className = "explorer-stat-empty";
    loading.textContent = "Chargement du graphe interactif…";
    container.appendChild(loading);

    try {
        const vis = await loadVisNetwork();
        const graphData = buildCooccurrenceData(
            files, properties, Infinity, colorProperty, colorByProperty
        );
        container.innerHTML = "";

        if (!graphData.nodes.length) {
            const empty = document.createElement("div");
            empty.className = "explorer-stat-empty";
            empty.textContent = "Aucune valeur à représenter pour les propriétés sélectionnées et les notes filtrées.";
            container.appendChild(empty);
            return;
        }

        renderGraphLegend(
            container, properties, graphData.colorLegend, colorProperty, colorByProperty
        );

        const info = document.createElement("div");
        info.className = "explorer-graph-info";
        info.textContent = `${graphData.nodes.length} nœud(s) affiché(s) sur ${graphData.totalNodes} · ${graphData.edges.length} lien(s) affiché(s) · ${files.length} note(s) analysée(s).`;
        if (graphData.totalNodes > graphData.nodes.length) {
            info.textContent += " Seules les 100 valeurs les plus fréquentes sont affichées.";
        }
        container.appendChild(info);

        const networkContainer = document.createElement("div");
        networkContainer.className = "explorer-network-canvas";
        container.appendChild(networkContainer);

        graphNetwork = new vis.Network(
            networkContainer,
            {
                nodes: new vis.DataSet(graphData.nodes),
                edges: new vis.DataSet(graphData.edges)
            },
            {
                autoResize: true,
                height: "560px",
                nodes: {
                    borderWidth: 2,
                    shadow: true,
                    scaling: { min: 12, max: 42 },
                    font: { face: "Arial", size: 13 }
                },
                edges: {
                    scaling: { min: 1, max: 8 },
                    smooth: { type: "dynamic" },
                    selectionWidth: 2,
                    hoverWidth: 2
                },
                physics: {
                    enabled: true,
                    solver: "forceAtlas2Based",
                    forceAtlas2Based: {
                        gravitationalConstant: -55,
                        centralGravity: 0.012,
                        springLength: 135,
                        springConstant: 0.08,
                        damping: 0.42,
                        avoidOverlap: 0.7
                    },
                    stabilization: {
                        enabled: true,
                        iterations: 250,
                        updateInterval: 25
                    }
                },
                interaction: {
                    hover: true,
                    tooltipDelay: 150,
                    navigationButtons: true,
                    keyboard: { enabled: true },
                    multiselect: true
                }
            }
        );

        // Le clic sur un sommet ajoute sa valeur au critère « Avec » associé.
        graphNetwork.on("click", params => {
            if (!params.nodes || params.nodes.length === 0) return;

            const clickedNodeId = params.nodes[0];
            const clickedNode = graphData.nodes.find(node =>
                node.id === clickedNodeId
            );

            if (clickedNode) {
                addGraphNodeToCriteria(clickedNode);
            }
        });

        graphNetwork.on("hoverNode", () => {
            networkContainer.style.cursor = "pointer";
        });

        graphNetwork.on("blurNode", () => {
            networkContainer.style.cursor = "default";
        });

    } catch (error) {
        container.innerHTML = "";
        const message = document.createElement("div");
        message.className = "explorer-stat-empty";
        message.textContent = `Le graphe vis-network n'a pas pu être chargé : ${error.message} Vérifie ta connexion Internet ou l'accès au CDN.`;
        container.appendChild(message);
        console.error("Explorateur Obsidian - vis-network", error);
    }
}


/* ============================================================
   CSS
   ============================================================ */

const style =
    document.createElement(
        "style"
    );

style.textContent = `

.explorer {
    width: 100%;
    box-sizing: border-box;
}

.explorer *,
.explorer *::before,
.explorer *::after {
    box-sizing: border-box;
}


/* ============================================================
   BARRE D'OUTILS
   ============================================================ */

.explorer-toolbar {
    display: flex !important;
    flex-direction: row !important;
    flex-wrap: wrap !important;
    justify-content: flex-start !important;
    align-items: flex-end !important;
    width: 100% !important;
    margin: 0 0 16px 0 !important;
    padding: 12px !important;
    gap: 10px !important;
    text-align: left !important;
    float: none !important;

    border: 1px solid
        var(--background-modifier-border);

    border-radius: 8px;
}

.explorer-toolbar-group {
    display: flex !important;
    flex: 0 0 auto !important;
    flex-direction: column !important;
    align-items: flex-start !important;
    gap: 4px;
}

.explorer-toolbar-group label {
    font-size: 0.85em;
    font-weight: 600;
}

.explorer-toolbar select,
.explorer-toolbar input {
    min-width: 170px;
}


.explorer-buttons {
    display: flex !important;
    flex-wrap: wrap !important;
    gap: 6px;
}


/* ============================================================
   SECTIONS
   ============================================================ */

.explorer-section {
    margin: 18px 0;
}

.explorer-section-title {
    font-size: 1.1em;
    font-weight: 700;
    margin-bottom: 8px;
}


/* ============================================================
   CRITÈRES
   ============================================================ */

.explorer-criteria {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.explorer-criterion {
    border: 1px solid
        var(--background-modifier-border);

    border-radius: 8px;
    padding: 10px;
}

.explorer-criterion-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 10px;
}

.explorer-criterion-body {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.explorer-criterion-body > select {
    width: 100%;
    max-width: 400px;
}


/* ============================================================
   NULL / NON NULL
   ============================================================ */

.explorer-null-options {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;

    padding: 8px 10px;

    border: 1px solid
        var(--background-modifier-border);

    border-radius: 6px;

    background:
        var(--background-secondary);
}

.explorer-check-label {
    display: flex;
    align-items: center;
    gap: 6px;
    cursor: pointer;
}


/* ============================================================
   AVEC / SANS
   ============================================================ */

.explorer-text-forms {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 14px;
}

@media (max-width: 800px) {
    .explorer-text-forms {
        grid-template-columns: 1fr;
    }
}

.explorer-value-form {
    border: 1px solid
        var(--background-modifier-border);

    border-radius: 7px;
    padding: 10px;
}

.explorer-value-form-title {
    font-weight: 700;
    margin-bottom: 8px;
}

.explorer-autocomplete {
    position: relative;
}

.explorer-autocomplete-input {
    width: 100%;
}

.explorer-autocomplete-list {
    max-height: 220px;
    overflow-y: auto;

    margin-top: 4px;

    border: 1px solid
        var(--background-modifier-border);

    border-radius: 6px;
}

.explorer-autocomplete-item {
    display: flex;
    justify-content: space-between;
    gap: 10px;

    padding: 6px 8px;

    cursor: pointer;
}

.explorer-autocomplete-item:hover {
    background:
        var(--background-modifier-hover);
}

.explorer-autocomplete-count {
    opacity: 0.65;
    font-size: 0.85em;
}

.explorer-selected-values {
    display: flex;
    flex-wrap: wrap;
    gap: 5px;
    margin-top: 8px;
}

.explorer-selected-value {
    display: inline-flex;
    align-items: center;
    gap: 4px;

    padding: 3px 7px;

    border-radius: 12px;

    background:
        var(--interactive-accent);

    color:
        var(--text-on-accent);

    font-size: 0.85em;
}

.explorer-selected-value-remove {
    border: none;
    background: transparent;
    color: inherit;
    cursor: pointer;
    padding: 0;
}

.explorer-with-all {
    display: flex;
    align-items: center;
    gap: 6px;
    margin-top: 10px;
    font-size: 0.9em;
}


/* ============================================================
   NUMÉRIQUE / SLIDER
   ============================================================ */

.explorer-numeric {
    padding: 10px;

    border: 1px solid
        var(--background-modifier-border);

    border-radius: 7px;
}

.explorer-numeric-title {
    font-weight: 700;
    margin-bottom: 12px;
}

.explorer-range-container {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.explorer-range-group {
    display: grid;

    grid-template-columns:
        80px minmax(150px, 1fr) 80px;

    align-items: center;

    gap: 10px;
}

.explorer-range-group label {
    font-weight: 600;
}

.explorer-range-group input[type="range"] {
    width: 100%;
}

.explorer-range-value {
    text-align: right;
    font-family: var(--font-monospace);
}

.explorer-numeric-manual {
    display: flex;
    align-items: center;
    gap: 5px;
    margin-top: 12px;
}

.explorer-numeric-manual input {
    width: 120px;
}


/* ============================================================
   STATISTIQUES
   ============================================================ */

.explorer-statistics {
    border: 1px solid
        var(--background-modifier-border);

    border-radius: 8px;

    overflow: hidden;
}

.explorer-statistics-header {
    display: flex;
    align-items: center;
    gap: 8px;

    padding: 10px 12px;

    cursor: pointer;

    user-select: none;

    font-weight: 700;

    background:
        var(--background-secondary);
}

.explorer-statistics-header:hover {
    background:
        var(--background-modifier-hover);
}

.explorer-statistics-arrow {
    display: inline-block;
    width: 16px;
}

.explorer-statistics-content {
    padding: 12px;
}

.explorer-statistics-summary {
    margin-bottom: 12px;
    opacity: 0.75;
}

.explorer-stat-criterion {
    border-bottom: 1px solid
        var(--background-modifier-border);

    padding: 8px 0;
}

.explorer-stat-criterion:last-child {
    border-bottom: none;
}

.explorer-stat-criterion-title {
    font-weight: 700;
    margin-bottom: 6px;
}

.explorer-stat-lines {
    display: flex;
    flex-direction: column;
    gap: 5px;
}

.explorer-stat-button,
.explorer-stat-value {
    width: fit-content;
    text-align: left;
    cursor: pointer;
}

.explorer-stat-details {
    margin: 5px 0 8px 18px;

    padding: 7px;

    border-left: 2px solid
        var(--background-modifier-border);
}

.explorer-stat-note {
    padding: 5px 0;
}

.explorer-stat-note-name {
    font-weight: 600;
}

.explorer-stat-note-path {
    opacity: 0.65;
    font-size: 0.8em;
}

.explorer-stat-note-values {
    margin-top: 2px;
    font-size: 0.85em;
}

.explorer-stat-value {
    display: block;
    margin: 2px 0;
}

.explorer-stat-empty {
    opacity: 0.65;
    padding: 8px 0;
}


/* ============================================================
   RÉSULTATS
   ============================================================ */

.explorer-results-search {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 5px;
    margin: 0 0 12px 0;
}

.explorer-results-search label {
    font-size: 0.9em;
    font-weight: 600;
}

.explorer-results-search input[type="search"] {
    width: min(100%, 420px);
    min-width: 220px;
}

.explorer-results {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.explorer-result-count {
    font-weight: 700;
    margin-bottom: 4px;
}

.explorer-result {
    display: flex;
    gap: 14px;

    border: 1px solid
        var(--background-modifier-border);

    border-radius: 8px;

    padding: 12px;
}

.explorer-result-image-container {
    width: 150px;
    min-width: 150px;

    display: flex;
    align-items: flex-start;
    justify-content: center;
}

.explorer-result-image {
    max-width: 150px;
    max-height: 150px;

    object-fit: contain;

    border-radius: 6px;
}

.explorer-result-content {
    flex: 1;
    min-width: 0;
}

.explorer-result-title {
    font-size: 1.05em;
    font-weight: 700;
}

.explorer-result-path {
    font-size: 0.82em;
    opacity: 0.65;
    word-break: break-all;
}

.explorer-result-dates {
    font-size: 0.8em;
    opacity: 0.65;
    margin: 4px 0 8px;
}

.explorer-result-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-bottom: 8px;
}

.explorer-result-details {
    padding-top: 8px;

    border-top: 1px solid
        var(--background-modifier-border);
}

.explorer-property {
    display: flex;
    gap: 10px;
    padding: 3px 0;
}

.explorer-property-name {
    min-width: 150px;
}

.explorer-property-value {
    word-break: break-word;
}

.explorer-markdown {
    margin-top: 8px;
}

.explorer-markdown pre {
    white-space: pre-wrap;
}

.explorer-empty {
    opacity: 0.65;
    padding: 8px 0;
}


/* ============================================================
   GRAPHE VIS-NETWORK
   ============================================================ */

.explorer-graph-controls {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px 14px;
    margin-bottom: 12px;
}

.explorer-graph-color-control {
    display: inline-flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 6px;
    margin: 4px 12px 4px 0;
}

.explorer-graph-color-control select {
    max-width: 220px;
}

.explorer-graph-properties {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 14px;
    padding: 10px;
    margin-bottom: 12px;
    border: 1px solid var(--background-modifier-border);
    border-radius: 7px;
    background: var(--background-secondary);
}

.explorer-graph-property {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    cursor: pointer;
}

.explorer-graph-legend {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 16px;
    margin: 4px 0 10px;
}

.explorer-graph-legend-item {
    display: inline-flex;
    align-items: center;
    gap: 5px;
    font-size: 0.9em;
}

.explorer-graph-legend-symbol {
    font-size: 1.15em;
    font-weight: 700;
}

.explorer-graph-info {
    opacity: 0.7;
    font-size: 0.82em;
    margin-bottom: 8px;
}

.explorer-network-canvas {
    width: 100%;
    height: 560px;
    border: 1px solid var(--background-modifier-border);
    border-radius: 8px;
    overflow: hidden;
    background: var(--background-primary);
}

.explorer-graph-button {
    cursor: pointer;
}

`;


/* ============================================================
   INSTALLATION DU CSS
   ============================================================ */

root.appendChild(style);


/* ============================================================
   RENDU GLOBAL
   ============================================================ */

async function renderAll() {

    let appContainer =
        root.querySelector(
            ".explorer"
        );

    if (!appContainer) {

        appContainer =
            document.createElement(
                "div"
            );

        appContainer.className =
            "explorer";

        root.appendChild(
            appContainer
        );
    }

    if (graphNetwork) {
        graphNetwork.destroy();
        graphNetwork = null;
    }

    appContainer.innerHTML = "";


    /* ========================================================
       BARRE D'OUTILS
       ======================================================== */

    const toolbar =
        document.createElement(
            "div"
        );

    toolbar.className =
        "explorer-toolbar";


    /* DOSSIER */

    const folderGroup =
        document.createElement(
            "div"
        );

    folderGroup.className =
        "explorer-toolbar-group";

    const folderLabel =
        document.createElement(
            "label"
        );

    folderLabel.textContent =
        "Dossier";

    const folderSelect =
        document.createElement(
            "select"
        );

    for (
        const folder
        of getFolders()
    ) {

        const option =
            document.createElement(
                "option"
            );

        option.value =
            folder;

        option.textContent =
            folder ||
            "(Tout le coffre)";

        option.selected =
            folder ===
            state.selectedFolder;

        folderSelect.appendChild(
            option
        );
    }

    folderSelect.onchange = () => {

        state.selectedFolder =
            folderSelect.value;

        const properties =
            getProperties(
                getFilesForFolder(
                    state.selectedFolder
                )
            );

        if (
            !properties.includes(
                state.selectedImageProperty
            )
        ) {

            state.selectedImageProperty =
                "";
        }

        if (
            !properties.includes(
                state.selectedTitleProperty
            )
        ) {

            state.selectedTitleProperty =
                properties.includes("title")
                    ? "title"
                    : "";
        }

        if (
            !properties.includes(
                state.selectedUrlProperty
            )
        ) {
            state.selectedUrlProperty = "";
        }

        renderAll();
    };

    folderGroup.appendChild(
        folderLabel
    );

    folderGroup.appendChild(
        folderSelect
    );

    toolbar.appendChild(
        folderGroup
    );


    /* IMAGE */

    const imageGroup =
        document.createElement(
            "div"
        );

    imageGroup.className =
        "explorer-toolbar-group";

    const imageLabel =
        document.createElement(
            "label"
        );

    imageLabel.textContent =
        "Propriété image";

    const imageSelect =
        document.createElement(
            "select"
        );

    const noImage =
        document.createElement(
            "option"
        );

    noImage.value =
        "";

    noImage.textContent =
        "Aucune image";

    imageSelect.appendChild(
        noImage
    );

    const folderFiles =
        getFilesForFolder(
            state.selectedFolder
        );

    const properties =
        getProperties(
            folderFiles
        );

    for (
        const property
        of properties
    ) {

        const option =
            document.createElement(
                "option"
            );

        option.value =
            property;

        option.textContent =
            property;

        option.selected =
            property ===
            state.selectedImageProperty;

        imageSelect.appendChild(
            option
        );
    }

    imageSelect.onchange = () => {

        state.selectedImageProperty =
            imageSelect.value;

        renderAll();
    };

    imageGroup.appendChild(
        imageLabel
    );

    imageGroup.appendChild(
        imageSelect
    );

    toolbar.appendChild(
        imageGroup
    );


    /* NOM DES RÉSULTATS */

    const titleGroup =
        document.createElement(
            "div"
        );

    titleGroup.className =
        "explorer-toolbar-group";

    const titleLabel =
        document.createElement(
            "label"
        );

    titleLabel.textContent =
        "Nom des résultats";

    const titleSelect =
        document.createElement(
            "select"
        );

    const filenameOption =
        document.createElement(
            "option"
        );

    filenameOption.value =
        "";

    filenameOption.textContent =
        "Nom du fichier";

    filenameOption.selected =
        !state.selectedTitleProperty;

    titleSelect.appendChild(
        filenameOption
    );

    for (const property of properties) {

        const option =
            document.createElement(
                "option"
            );

        option.value =
            property;

        option.textContent =
            property;

        option.selected =
            property === state.selectedTitleProperty;

        titleSelect.appendChild(
            option
        );
    }

    titleSelect.onchange = () => {

        state.selectedTitleProperty =
            titleSelect.value;

        renderAll();
    };

    titleGroup.appendChild(
        titleLabel
    );

    titleGroup.appendChild(
        titleSelect
    );

    toolbar.appendChild(
        titleGroup
    );


    /* PROPRIÉTÉ URL : rend le titre et l’image cliquables */

    const urlGroup =
        document.createElement(
            "div"
        );

    urlGroup.className =
        "explorer-toolbar-group";

    const urlLabel =
        document.createElement(
            "label"
        );

    urlLabel.textContent =
        "Propriété URL";

    const urlSelect =
        document.createElement(
            "select"
        );

    const noUrlOption =
        document.createElement(
            "option"
        );

    noUrlOption.value = "";
    noUrlOption.textContent =
        "Aucune URL";
    noUrlOption.selected =
        !state.selectedUrlProperty;

    urlSelect.appendChild(
        noUrlOption
    );

    for (const property of properties) {

        const option =
            document.createElement(
                "option"
            );

        option.value = property;
        option.textContent = property;
        option.selected =
            property === state.selectedUrlProperty;

        urlSelect.appendChild(option);
    }

    urlSelect.onchange = () => {

        state.selectedUrlProperty =
            urlSelect.value;

        renderAll();
    };

    urlGroup.appendChild(urlLabel);
    urlGroup.appendChild(urlSelect);

    toolbar.appendChild(urlGroup);

    /* TRI */

    const sortGroup =
        document.createElement(
            "div"
        );

    sortGroup.className =
        "explorer-toolbar-group";

    const sortLabel =
        document.createElement(
            "label"
        );

    sortLabel.textContent =
        "Tri";

    const sortSelect =
        document.createElement(
            "select"
        );

    const sortOptions = [
        ["name", "Nom"],
        ["path", "Chemin"],
        ["created", "Date de création"],
        ["modified", "Date de modification"]
    ];

    const sortProperties = getProperties(
        getFilesForFolder(state.selectedFolder)
    );

    for (const property of sortProperties) {
        sortOptions.push([property, property]);
    }

    for (
        const [value, label]
        of sortOptions
    ) {

        const option =
            document.createElement(
                "option"
            );

        option.value =
            value;

        option.textContent =
            label;

        option.selected =
            state.sortField ===
            value;

        sortSelect.appendChild(
            option
        );
    }

    sortSelect.onchange = () => {

        state.sortField =
            sortSelect.value;

        renderAll();
    };

    sortGroup.appendChild(
        sortLabel
    );

    sortGroup.appendChild(
        sortSelect
    );

    toolbar.appendChild(
        sortGroup
    );


    /* ORDRE */

    const directionGroup =
        document.createElement(
            "div"
        );

    directionGroup.className =
        "explorer-toolbar-group";

    const directionLabel =
        document.createElement(
            "label"
        );

    directionLabel.textContent =
        "Ordre";

    const directionSelect =
        document.createElement(
            "select"
        );

    const asc =
        document.createElement(
            "option"
        );

    asc.value =
        "asc";

    asc.textContent =
        "Croissant";

    asc.selected =
        state.sortDirection ===
        "asc";

    const desc =
        document.createElement(
            "option"
        );

    desc.value =
        "desc";

    desc.textContent =
        "Décroissant";

    desc.selected =
        state.sortDirection ===
        "desc";

    directionSelect.appendChild(
        asc
    );

    directionSelect.appendChild(
        desc
    );

    directionSelect.onchange = () => {

        state.sortDirection =
            directionSelect.value;

        renderAll();
    };

    directionGroup.appendChild(
        directionLabel
    );

    directionGroup.appendChild(
        directionSelect
    );

    toolbar.appendChild(
        directionGroup
    );


    /* TRI DES VALEURS */

    const valueSortGroup =
        document.createElement(
            "div"
        );

    valueSortGroup.className =
        "explorer-toolbar-group";

    const valueSortLabel =
        document.createElement(
            "label"
        );

    valueSortLabel.textContent =
        "Tri des valeurs";

    const valueSortSelect =
        document.createElement(
            "select"
        );

    const countOption =
        document.createElement(
            "option"
        );

    countOption.value =
        "count";

    countOption.textContent =
        "Occurrences";

    countOption.selected =
        state.valueSort ===
        "count";

    const alphaOption =
        document.createElement(
            "option"
        );

    alphaOption.value =
        "alpha";

    alphaOption.textContent =
        "Alphabétique";

    alphaOption.selected =
        state.valueSort ===
        "alpha";

    valueSortSelect.appendChild(
        countOption
    );

    valueSortSelect.appendChild(
        alphaOption
    );

    valueSortSelect.onchange = () => {

        state.valueSort =
            valueSortSelect.value;

        renderAll();
    };

    valueSortGroup.appendChild(
        valueSortLabel
    );

    valueSortGroup.appendChild(
        valueSortSelect
    );

    toolbar.appendChild(
        valueSortGroup
    );


    appContainer.appendChild(
        toolbar
    );


    /* ========================================================
       CRITÈRES
       ======================================================== */

    const criteriaSection =
        document.createElement(
            "div"
        );

    criteriaSection.className =
        "explorer-section";

    const criteriaTitle =
        document.createElement(
            "div"
        );

    criteriaTitle.className =
        "explorer-section-title";

    criteriaTitle.textContent =
        "Critères";

    criteriaSection.appendChild(
        criteriaTitle
    );


    const criteriaButtons =
        document.createElement(
            "div"
        );

    criteriaButtons.className =
        "explorer-buttons";

    const addCriterion =
        document.createElement(
            "button"
        );

    addCriterion.textContent =
        "+ Ajouter un critère";

    addCriterion.onclick = () => {

        state.criteria.push(
            createCriterion()
        );

        renderAll();
    };

    criteriaButtons.appendChild(
        addCriterion
    );

    const createBaseButton = document.createElement("button");
    createBaseButton.type = "button";
    createBaseButton.textContent = "Créer une Base avec ces critères";
    createBaseButton.title = "Créer un fichier .base à la racine du coffre avec les critères, propriétés et le tri actuels";

    const baseNamePanel = document.createElement("div");
    baseNamePanel.className = "explorer-base-name-panel";
    baseNamePanel.style.display = "none";
    baseNamePanel.style.marginTop = "8px";
    baseNamePanel.style.display = "none";
    baseNamePanel.style.gap = "8px";
    baseNamePanel.style.alignItems = "center";
    baseNamePanel.style.flexWrap = "wrap";

    const baseNameLabel = document.createElement("label");
    baseNameLabel.textContent = "Nom du fichier : ";

    const baseNameInput = document.createElement("input");
    baseNameInput.type = "text";
    baseNameInput.value = "Nouvelle Base";
    baseNameInput.placeholder = "Nom de la Base";
    baseNameInput.style.minWidth = "180px";

    const confirmBaseButton = document.createElement("button");
    confirmBaseButton.type = "button";
    confirmBaseButton.textContent = "Créer";

    const cancelBaseButton = document.createElement("button");
    cancelBaseButton.type = "button";
    cancelBaseButton.textContent = "Annuler";

    baseNameLabel.appendChild(baseNameInput);
    baseNamePanel.appendChild(baseNameLabel);
    baseNamePanel.appendChild(confirmBaseButton);
    baseNamePanel.appendChild(cancelBaseButton);

    const closeBaseNamePanel = () => {
        baseNamePanel.style.display = "none";
    };

    createBaseButton.addEventListener("click", (event) => {
        event.preventDefault();
        event.stopPropagation();
        baseNamePanel.style.display = baseNamePanel.style.display === "none" ? "flex" : "none";
        if (baseNamePanel.style.display !== "none") {
            baseNameInput.focus();
            baseNameInput.select();
        }
    });

    confirmBaseButton.addEventListener("click", async (event) => {
        event.preventDefault();
        event.stopPropagation();
        confirmBaseButton.disabled = true;
        try {
            await createBaseFromCurrentCriteria(baseNameInput.value);
            closeBaseNamePanel();
        } finally {
            confirmBaseButton.disabled = false;
        }
    });

    cancelBaseButton.addEventListener("click", (event) => {
        event.preventDefault();
        event.stopPropagation();
        closeBaseNamePanel();
    });

    baseNameInput.addEventListener("keydown", (event) => {
        if (event.key === "Enter") confirmBaseButton.click();
        if (event.key === "Escape") closeBaseNamePanel();
    });

    criteriaButtons.appendChild(createBaseButton);
    criteriaSection.appendChild(baseNamePanel);

    // Bouton de duplication de la page avec les critères courants.
    const duplicateExplorerButton = document.createElement("button");
    duplicateExplorerButton.type = "button";
    duplicateExplorerButton.textContent = "Dupliquer l'explorateur avec ces critères";
    duplicateExplorerButton.title = "Créer une copie indépendante de cette page avec les critères actuels préremplis";

    const duplicateNamePanel = document.createElement("div");
    duplicateNamePanel.className = "explorer-duplicate-name-panel";
    duplicateNamePanel.style.display = "none";
    duplicateNamePanel.style.marginTop = "8px";
    duplicateNamePanel.style.gap = "8px";
    duplicateNamePanel.style.alignItems = "center";
    duplicateNamePanel.style.flexWrap = "wrap";

    const duplicateNameLabel = document.createElement("label");
    duplicateNameLabel.textContent = "Nom de la nouvelle page : ";

    const duplicateNameInput = document.createElement("input");
    duplicateNameInput.type = "text";
    duplicateNameInput.value = "Copie de l'explorateur";
    duplicateNameInput.placeholder = "Nom de la page";
    duplicateNameInput.style.minWidth = "200px";

    const confirmDuplicateButton = document.createElement("button");
    confirmDuplicateButton.type = "button";
    confirmDuplicateButton.textContent = "Dupliquer";

    const cancelDuplicateButton = document.createElement("button");
    cancelDuplicateButton.type = "button";
    cancelDuplicateButton.textContent = "Annuler";

    duplicateNameLabel.appendChild(duplicateNameInput);
    duplicateNamePanel.appendChild(duplicateNameLabel);
    duplicateNamePanel.appendChild(confirmDuplicateButton);
    duplicateNamePanel.appendChild(cancelDuplicateButton);

    const closeDuplicateNamePanel = () => {
        duplicateNamePanel.style.display = "none";
    };

    duplicateExplorerButton.addEventListener("click", (event) => {
        event.preventDefault();
        event.stopPropagation();
        duplicateNamePanel.style.display = duplicateNamePanel.style.display === "none" ? "flex" : "none";
        if (duplicateNamePanel.style.display !== "none") {
            duplicateNameInput.focus();
            duplicateNameInput.select();
        }
    });

    confirmDuplicateButton.addEventListener("click", async (event) => {
        event.preventDefault();
        event.stopPropagation();
        confirmDuplicateButton.disabled = true;
        try {
            await duplicateExplorerWithCriteria(duplicateNameInput.value);
            closeDuplicateNamePanel();
        } finally {
            confirmDuplicateButton.disabled = false;
        }
    });

    cancelDuplicateButton.addEventListener("click", (event) => {
        event.preventDefault();
        event.stopPropagation();
        closeDuplicateNamePanel();
    });

    duplicateNameInput.addEventListener("keydown", (event) => {
        if (event.key === "Enter") confirmDuplicateButton.click();
        if (event.key === "Escape") closeDuplicateNamePanel();
    });

    criteriaButtons.appendChild(duplicateExplorerButton);
    criteriaSection.appendChild(duplicateNamePanel);

    criteriaSection.appendChild(
        criteriaButtons
    );


    const criteria =
        document.createElement(
            "div"
        );

    criteria.className =
        "explorer-criteria";

    renderCriteria(
        criteria
    );

    criteriaSection.appendChild(
        criteria
    );

    appContainer.appendChild(
        criteriaSection
    );


    /* ========================================================
       STATISTIQUES REPLIABLES
       ======================================================== */

    const statisticsSection =
        document.createElement(
            "div"
        );

    statisticsSection.className =
        "explorer-section explorer-statistics";


    const statisticsHeader =
        document.createElement(
            "div"
        );

    statisticsHeader.className =
        "explorer-statistics-header";


    const arrow =
        document.createElement(
            "span"
        );

    arrow.className =
        "explorer-statistics-arrow";

    arrow.textContent =
        state.statisticsOpen
            ? "▼"
            : "▶";


    const headerText =
        document.createElement(
            "span"
        );

    headerText.textContent =
        "Statistiques";


    const filteredFiles =
        getFilteredFiles();


    const summary =
        document.createElement(
            "span"
        );

    summary.style.opacity =
        "0.65";

    summary.textContent =
        `(${filteredFiles.length} note(s))`;


    statisticsHeader.appendChild(
        arrow
    );

    statisticsHeader.appendChild(
        headerText
    );

    statisticsHeader.appendChild(
        summary
    );


    statisticsHeader.onclick = () => {

        state.statisticsOpen =
            !state.statisticsOpen;

        renderAll();
    };


    statisticsSection.appendChild(
        statisticsHeader
    );


    if (
        state.statisticsOpen
    ) {

        const statisticsContent =
            document.createElement(
                "div"
            );

        statisticsContent.className =
            "explorer-statistics-content";

        renderStatistics(
            statisticsContent,
            filteredFiles
        );

        statisticsSection.appendChild(
            statisticsContent
        );
    }


    appContainer.appendChild(
        statisticsSection
    );


    /* ========================================================
       GRAPHE DE COOCCURRENCES REPLIABLE
       ======================================================== */

    const graphSection = document.createElement("div");
    graphSection.className = "explorer-section explorer-statistics";

    const graphHeader = document.createElement("div");
    graphHeader.className = "explorer-statistics-header";

    const graphArrow = document.createElement("span");
    graphArrow.className = "explorer-statistics-arrow";
    graphArrow.textContent = state.graphOpen ? "▼" : "▶";

    const graphTitle = document.createElement("span");
    graphTitle.textContent = "Network";

    const graphHeaderSummary = document.createElement("span");
    graphHeaderSummary.style.opacity = "0.65";
    graphHeaderSummary.textContent = `(${filteredFiles.length} note(s))`;

    graphHeader.append(graphArrow, graphTitle, graphHeaderSummary);
    graphHeader.onclick = () => {
        state.graphOpen = !state.graphOpen;
        renderAll();
    };
    graphSection.appendChild(graphHeader);

    if (state.graphOpen) {
        const graphContent = document.createElement("div");
        graphContent.className = "explorer-statistics-content";

		const graphFiles = getFilesForFolder(state.selectedFolder);
		const availableGraphProperties = getMultiValueProperties(graphFiles);

        state.graphSelectedProperties = state.graphSelectedProperties.filter(property =>
            availableGraphProperties.includes(property)
        );

        const controls = document.createElement("div");
        controls.className = "explorer-graph-controls";

        const selectAllButton = document.createElement("button");
        selectAllButton.className = "explorer-graph-button";
        selectAllButton.textContent = "Tout sélectionner";
        selectAllButton.onclick = () => {
            state.graphSelectedProperties = [...availableGraphProperties];
            renderAll();
        };

        const clearButton = document.createElement("button");
        clearButton.className = "explorer-graph-button";
        clearButton.textContent = "Tout désélectionner";
        clearButton.onclick = () => {
            state.graphSelectedProperties = [];
            renderAll();
        };

        controls.append(selectAllButton, clearButton);
        graphContent.appendChild(controls);

        if (!availableGraphProperties.length) {
            const empty = document.createElement("div");
            empty.className = "explorer-stat-empty";
            empty.textContent = "Aucune propriété contenant une liste YAML n'a été trouvée dans ce dossier.";
            graphContent.appendChild(empty);
        } else {
            const propertyChoices = document.createElement("div");
            propertyChoices.className = "explorer-graph-properties";

            availableGraphProperties.forEach(property => {
                const label = document.createElement("label");
                label.className = "explorer-graph-property";

                const checkbox = document.createElement("input");
                checkbox.type = "checkbox";
                checkbox.checked = state.graphSelectedProperties.includes(property);
                checkbox.onchange = () => {
                    if (checkbox.checked) {
                        if (!state.graphSelectedProperties.includes(property)) {
                            state.graphSelectedProperties.push(property);
                        }
                    } else {
                        state.graphSelectedProperties = state.graphSelectedProperties.filter(item => item !== property);
                    }
                    renderAll();
                };

                const text = document.createElement("span");
                text.textContent = property;
                label.append(checkbox, text);
                propertyChoices.appendChild(label);
            });

            graphContent.appendChild(propertyChoices);

            // Paramètres facultatifs de coloration des sommets.
            const colorControls = document.createElement("div");
            colorControls.className = "explorer-graph-controls";
            colorControls.style.marginTop = "12px";

            const selectedForColoring = state.graphSelectedProperties;
            const validColorProperty = selectedForColoring.includes(state.graphColorProperty);
            // La propriété utilisée pour la coloration peut être n'importe quelle
            // propriété du dossier, même si elle n'est pas cochée dans Dépendances.
            const validColorByProperty = availableGraphProperties.includes(state.graphColorByProperty)
                && state.graphColorByProperty !== state.graphColorProperty;

            if (!validColorProperty) state.graphColorProperty = "";
            if (!validColorByProperty) state.graphColorByProperty = "";

            if (selectedForColoring.length >= 1 && availableGraphProperties.length >= 2) {
                const primaryLabel = document.createElement("label");
                primaryLabel.className = "explorer-graph-color-control";
                primaryLabel.textContent = "Propriété dont les sommets seront colorés : ";

                const primarySelect = document.createElement("select");
                primarySelect.className = "dropdown";
                const primaryEmpty = document.createElement("option");
                primaryEmpty.value = "";
                primaryEmpty.textContent = "Aucune";
                primarySelect.appendChild(primaryEmpty);

                selectedForColoring.forEach(property => {
                    const option = document.createElement("option");
                    option.value = property;
                    option.textContent = property;
                    primarySelect.appendChild(option);
                });
                primarySelect.value = state.graphColorProperty;
                primarySelect.onchange = () => {
                    state.graphColorProperty = primarySelect.value;
                    if (state.graphColorByProperty === state.graphColorProperty) {
                        state.graphColorByProperty = "";
                    }
                    renderAll();
                };
                primaryLabel.appendChild(primarySelect);

                const secondaryLabel = document.createElement("label");
                secondaryLabel.className = "explorer-graph-color-control";
                secondaryLabel.textContent = "Colorer selon : ";

                const secondarySelect = document.createElement("select");
                secondarySelect.className = "dropdown";
                const secondaryEmpty = document.createElement("option");
                secondaryEmpty.value = "";
                secondaryEmpty.textContent = "Aucune";
                secondarySelect.appendChild(secondaryEmpty);

                availableGraphProperties
                    .filter(property => property !== state.graphColorProperty)
                    .forEach(property => {
                        const option = document.createElement("option");
                        option.value = property;
                        option.textContent = property;
                        secondarySelect.appendChild(option);
                    });
                secondarySelect.value = state.graphColorByProperty;
                secondarySelect.disabled = !state.graphColorProperty;
                secondarySelect.onchange = () => {
                    state.graphColorByProperty = secondarySelect.value;
                    renderAll();
                };
                secondaryLabel.appendChild(secondarySelect);

                colorControls.append(primaryLabel, secondaryLabel);
                graphContent.appendChild(colorControls);
            } else {
                state.graphColorProperty = "";
                state.graphColorByProperty = "";
            }

            const graphCanvas = document.createElement("div");
            graphCanvas.className = "explorer-graph-render";
            graphContent.appendChild(graphCanvas);

            await renderCooccurrenceNetwork(
                graphCanvas,
                filteredFiles,
                state.graphSelectedProperties,
                state.graphColorProperty,
                state.graphColorByProperty
            );
        }

        graphSection.appendChild(graphContent);
    }

    appContainer.appendChild(graphSection);


    /* ========================================================
       RÉSULTATS
       ======================================================== */

    const resultsSection =
        document.createElement(
            "div"
        );

    resultsSection.className =
        "explorer-section";


    const resultsTitle =
        document.createElement(
            "div"
        );

    resultsTitle.className =
        "explorer-section-title";

    resultsTitle.textContent =
        "Résultats";

    resultsSection.appendChild(
        resultsTitle
    );


    const resultsSearchGroup = document.createElement("div");
    resultsSearchGroup.className = "explorer-results-search";

    const resultsSearchLabel = document.createElement("label");
    resultsSearchLabel.textContent = "Rechercher dans les noms des résultats";

    const resultsSearchInput = document.createElement("input");
    resultsSearchInput.type = "search";
    resultsSearchInput.placeholder = "Rechercher dans le nom affiché...";
    resultsSearchInput.value = state.resultsSearch;
    resultsSearchInput.setAttribute("aria-label", "Filtrer les résultats selon le nom affiché");
    resultsSearchInput.oninput = () => {
        state.resultsSearch = resultsSearchInput.value;
        state.displayedCount = state.pageSize === "all" ? filteredFiles.length : (state.pageSize || 20);
        renderResultsOnly();
    };

    resultsSearchGroup.append(resultsSearchLabel, resultsSearchInput);
    resultsSection.appendChild(resultsSearchGroup);

    const results = document.createElement("div");
    results.className = "explorer-results explorer-results-list";

    resultsSection.appendChild(results);
    appContainer.appendChild(resultsSection);

    await renderResults(results, filteredFiles);
}


/* ============================================================
   LANCEMENT
   ============================================================ */

await renderAll();
```