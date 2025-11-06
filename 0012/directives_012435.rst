.. file-id: 12435
.. generated: 2025-11-06T03:45:03.222552Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python

    print('hello')
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 50%
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_11.png
    :align: left
    :width: 480px

    Test only.

.. separator: 4

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 240px
.. code-block:: yaml

    key: value
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_73.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/fig_69.png
    :align: center
    :width: 120px

    Sample caption.

.. separator: 1

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.

.. separator: 4

.. note::

    Curabitur sodales ligula in libero.

.. separator: 4

.. code-block:: bash

    echo hello

.. separator: 6

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 480px
.. code-block:: bash

    echo hello
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_9.png
    :alt: icon
    :align: right
    :width: 75%
.. figure:: /images/fig_98.png
    :align: center
    :width: 50%

    Demo figure.
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
    :unknown-opt: foo
