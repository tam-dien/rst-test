.. file-id: 15752
.. generated: 2025-11-06T03:45:03.812671Z

Directive Stress Suite
======================

.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 240px

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 480px
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 120px
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_80.png
    :align: center
    :width: 75%

    Test only.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_62.png
    :align: left
    :width: 480px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. code-block:: json

    { "k": "v" }
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. code-block:: json

    { "k": "v" }

.. separator: 10

.. figure:: /images/fig_98.png
    :align: left
    :width: 120px

    Demo figure.
.. figure:: /images/fig_88.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_39.png
    :align: right
    :width: 120px

    Sample caption.

.. separator: 6

.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 240px
.. code-block:: yaml

    key: value
.. figure:: /images/fig_72.png
    :align: right
    :width: 120px

    Demo figure.
.. figure:: /images/fig_42.png
    :align: left
    :width: 50%

    Demo figure.

.. separator: 9

.. figure:: /images/fig_71.png
    :align: left
    :width: 50%

    Performance case.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
