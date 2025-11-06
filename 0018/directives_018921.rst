.. file-id: 18921
.. generated: 2025-11-06T03:45:04.432863Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. figure:: /images/fig_77.png
    :align: right
    :width: 50%

    Test only.

.. separator: 5

.. code-block:: yaml

    key: value
.. code-block:: bash

    echo hello
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_31.png
    :align: right
    :width: 120px

    Caption with *emphasis*.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: text

    console.log("hello")

.. separator: 4

.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 3

.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 75%
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. figure:: /images/fig_49.png
    :align: right
    :width: 480px

    Demo figure.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. figure:: /images/fig_79.png
    :align: left
    :width: 75%

    Sample caption.
.. code-block:: yaml

    key: value

.. separator: 7

.. figure:: /images/fig_64.png
    :align: right
    :width: 50%

    Sample caption.

.. separator: 6

.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.

.. separator: 2

.. figure:: /images/fig_24.png
    :align: left
    :width: 240px

    Caption with *emphasis*.
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. code-block:: bash
