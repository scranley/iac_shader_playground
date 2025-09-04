pipeline {
  agent any
  options { timestamps() }

  parameters {
    string(name: 'BRANCH', defaultValue: 'develop', description: 'Blender authoring repo branch')
    string(name: 'BLENDER_BIN', defaultValue: '/usr/bin/blender', description: 'Path to Blender binary')
    string(name: 'GODOT_BIN', defaultValue: '/home/jenkins/godot_4_4_1/godot', description: 'Path to Godot 4.x binary (headless-capable)')
    string(name: 'GODOT_PROJECT_DIR', defaultValue: '/home/jenkins/godot_shader_room', description: 'Path to your Godot project')
    string(name: 'SPEC', defaultValue: 'authoring/shaderspec.json', description: 'Shader spec JSON path (in repo)')
    string(name: 'RES', defaultValue: '2048', description: 'Bake resolution (e.g., 1024/2048/4096)')
    booleanParam(name: 'NO_ORM', defaultValue: false, description: 'Disable ORM packing (R=AO, G=Roughness, B=Metallic)')
  }

  environment {
    BUILD_DIR = 'authoring/build'
    AUTHORING_BLEND = 'authoring/shader_lab.blend'
    AUTHORING_SCRIPT = 'authoring/build_and_bake.py'
    MATERIALS_TARGET = "${GODOT_PROJECT_DIR}/materials"
  }

  stages {

    stage('Clone Repository (Blender authoring)') {
      steps {
        git branch: "${params.BRANCH}", url: 'https://github.com/scranley/blender_shader.git'
      }
    }

    stage('Bake & Codegen (Blender headless)') {
      steps {
        sh '''
          set -euo pipefail
          echo "Blender: ${BLENDER_BIN}"
          mkdir -p "${BUILD_DIR}"

          # Build & bake with ORM packing by default (omit --no-orm)
          NO_ORM_FLAG=""
          if [ "${NO_ORM}" = "true" ]; then
            NO_ORM_FLAG="--no-orm"
          fi

          "${BLENDER_BIN}" -b "${AUTHORING_BLEND}" \
            -P "${AUTHORING_SCRIPT}" -- \
            --spec "${SPEC}" \
            --out "${BUILD_DIR}" \
            --res "${RES}" \
            ${NO_ORM_FLAG}

          echo "Artifacts generated in ${BUILD_DIR}"
          ls -la "${BUILD_DIR}" || true
        '''
      }
    }

    stage('Archive Shader Artifacts') {
      steps {
        archiveArtifacts artifacts: "${BUILD_DIR}/*", fingerprint: true, allowEmptyArchive: false
        stash name: 'shader_artifacts', includes: "${BUILD_DIR}/*"
      }
    }

    stage('Sync to Godot project') {
      steps {
        sh '''
          set -euo pipefail
          echo "Godot project dir: ${GODOT_PROJECT_DIR}"
          mkdir -p "${MATERIALS_TARGET}"
          rsync -a --delete "${BUILD_DIR}/" "${MATERIALS_TARGET}/"
          echo "Synced artifacts to ${MATERIALS_TARGET}"
        '''
      }
    }

    stage('Godot Headless Reimport') {
      steps {
        sh '''
          set -euo pipefail
          echo "Godot: ${GODOT_BIN}"
          # Re-import assets so ORM channel mapping & normals are recognized by the editor
          "${GODOT_BIN}" --headless --path "${GODOT_PROJECT_DIR}" --import
          echo "Godot import complete."
        '''
      }
    }
  }

  post {
    success {
      echo "Shader bake + sync complete. Materials are in ${GODOT_PROJECT_DIR}/materials"
    }
    always {
      // drop in any logs you want to keep, or junit if you add tests later
    }
  }
}
