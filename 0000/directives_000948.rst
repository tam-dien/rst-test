.. file-id: 948
.. generated: 2025-11-06T03:45:01.201547Z

Directive Stress Suite
======================

.. code-block:: python

    print('hello')

.. separator: 4

.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 120px
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 75%

.. separator: 2

.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 240px
.. note::

    Curabitur sodales ligula in libero.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 240px
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: yaml

    key: value

.. separator: 6

.. figure:: /images/fig_60.png
    :align: right
    :width: 50%

    Demo figure.
.. admonition:: Note

    Curabitur sodales ligula in libero.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 120px
.. figure:: /images/fig_31.png
    :align: center
    :width: 240px

    Performance case.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python

    print('hello')

.. separator: 1

.. note::

    Curabitur sodales ligula in libero.

.. separator: 6

.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_26.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_9.png
    :alt: diagram
    :align: right
    :width: 240px
.. code-block:: text

    console.log("hello")
.. code-block:: yaml

    key: value
.. code-block:: python

    print('hello')
.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_50.png
    :align: right
    :width: 50%

    Test only.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
.. code-block:: bash

    echo hello
.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. image:: /images/example_6.png
    :alt: diagram
    :align: left
    :width: 240px
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.
